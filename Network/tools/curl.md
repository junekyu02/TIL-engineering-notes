# curl로 요청과 응답 뜯어 보기

curl은 터미널에서 HTTP 요청을 하나 보내고, 받은 응답을 그대로 보여 주는 도구다.
브라우저가 알아서 해 주던 캐시, 리다이렉트, 쿠키가 빠져 있어서 요청과 응답만 따로 떼어 볼 수 있다.
이 글에서는 출력을 단계별로 읽는 법과, 원하는 요청을 만들고 시간을 재고 성공과 실패를 가리는 법을 정리한다.

### 무엇을 보고 싶은가: 기본 옵션 다섯 가지

`curl https://example.com`만 치면 `GET` 요청을 보내고 응답의 본문만 출력한다. 나머지는 옵션으로 꺼내 본다.

| 보고 싶은 것 | 옵션 | 알아 둘 점 |
|---|---|---|
| 응답 헤더와 본문 | `-i` | 실제 `GET`의 응답 |
| 응답 헤더만 | `-I` | [`HEAD`로 바꿔 보냄](../http/http-methods.md). `GET`과 답이 다른 서버도 있음 |
| 연결부터 요청, 응답까지 전부 | `-v` | 문제를 찾을 때 가장 먼저 |
| 본문은 버리고 싶을 때 | `-o /dev/null` | 헤더나 시간만 볼 때 함께 씀 |
| 진행 표시를 끄고 싶을 때 | `-sS` | `-s`만 쓰면 오류 문구까지 사라져서 `-S`를 붙임 |

### `-v` 출력 읽기: `*`, `>`, `<`

`-v`의 출력은 길지만 줄 맨 앞의 기호가 누구의 말인지 알려 준다. `example.com`에 보낸 결과에서 중요한 줄만 남겼다.

```bash
curl -sv -o /dev/null https://example.com
```

```
* Host example.com:443 was resolved.
* Connected to example.com (104.20.23.154) port 443
* SSL connection using TLSv1.3 / AEAD-CHACHA20-POLY1305-SHA256 / [blank] / UNDEF
* ALPN: server accepted h2
*  SSL certificate verify ok.
> GET / HTTP/2
> Host: example.com
> User-Agent: curl/8.7.1
> Accept: */*
>
< HTTP/2 200
< content-type: text/html; charset=utf-8
< age: 14050
```

- **`*`**: curl이 한 일. 이름 조회, 연결, [TLS 핸드셰이크](../tls/ssl-handshake.md)
- **`>`**: 내가 보낸 요청. 의도한 헤더가 정말 나갔는지 여기서 확인
- **`<`**: 서버가 보낸 응답

순서대로 찍히기 때문에 **마지막으로 나온 줄이 어디까지 갔는지를 말해 준다.** `Connected`가 없으면 연결 전에, `>`까지 나오고 멈췄으면 서버가 답을 만드는 동안 막힌 것이다.

![curl의 단계마다 -v에 보이는 줄, -w 변수, 실패했을 때의 종료 코드](images/curl-stages.svg)

### 요청 만들기: 헤더, 본문, 메서드

```bash
curl -i https://api.example.com/orders \
  -H 'Authorization: Bearer <토큰>' \
  --json '{"productId": 7, "quantity": 2}'
```

- **`-H`**: 헤더를 붙임
- **`-d`**: 본문을 붙임. 메서드는 저절로 `POST`가 되고, `Content-Type`은 HTML 폼 형식인 `application/x-www-form-urlencoded`
- **`--json`**: `-d`에 `Content-Type`과 `Accept`를 `application/json`으로 맞춘 것. 7.82보다 오래된 curl에는 없어서 `-d`와 `-H 'Content-Type: application/json'`을 함께 씀
- **`-X`**: `PUT`, `DELETE`처럼 메서드를 직접 정할 때

`-d`를 썼다면 `-X POST`는 필요 없다. `-X`는 요청 첫 줄의 글자만 바꿀 뿐 curl의 나머지 동작은 그대로 두기 때문에, 습관처럼 붙이면 리다이렉트에서 엉뚱한 요청이 나간다.

### 리다이렉트: `-L`을 붙이면 POST가 GET으로 바뀔 수 있다

curl은 기본으로 리다이렉트를 따라가지 않는다. `301`이나 `302`를 받으면 거기서 끝나고, `-L`을 붙여야 `Location`의 주소로 다시 요청한다.

`--json`으로 `POST`를 보냈는데 서버가 `302`로 답했을 때, 다음 주소에 도착하는 요청은 이렇게 달라진다.

| 명령 | 다음 주소에 도착한 요청 |
|---|---|
| `curl -L --json '…'` | `GET`, 본문 없음 |
| `curl -L -X POST --json '…'` | `POST`인데 본문 없음 |

첫째 줄은 브라우저와 같은 동작이다. 둘째 줄은 `-X` 때문에 메서드 이름만 `POST`로 남은 것이라, 서버는 빈 주문을 받는다.
메서드와 본문을 지켜야 하는 API라면 서버가 [`307`이나 `308`](../http/status-codes.md)로 답해야 하고, 부르는 쪽은 처음부터 최종 주소로 보내는 것이 안전하다.

### 시간 재기: `-w`로 느린 구간 찾기

```bash
curl -s -o /dev/null -w 'dns   %{time_namelookup}\ntcp   %{time_connect}\ntls   %{time_appconnect}\nfirst %{time_starttransfer}\ntotal %{time_total}\n' https://example.com
```

```
dns   0.001959
tcp   0.040483
tls   0.083946
first 0.130531
total 0.130627
```

값은 모두 시작부터 잰 누적 시간(초)이라, 앞의 값을 빼야 구간이 나온다.

| 구간 | 계산 | 길다면 |
|---|---|---|
| TCP 연결 | 40 − 2 = 38ms | 서버가 멀다. 왕복 한 번의 시간이다 |
| TLS | 84 − 40 = 44ms | 왕복이 더 들거나, 연결을 매번 새로 맺는다 |
| 첫 바이트까지 | 131 − 84 = 47ms | 왕복 한 번에 서버가 일한 시간이 더해진 값이다. 애플리케이션과 DB를 본다 |

TCP 구간이 왕복 한 번이라는 점을 쓰면 서버의 처리 시간을 어림할 수 있다. 여기서는 47 − 38 = 9ms쯤이다. 구간마다 무슨 일이 일어나는지는 [브라우저에 주소를 입력하면 일어나는 일](../http/browser-request-flow.md)에서 정리했다.

### 종료 코드: 404를 받아도 curl에게는 성공이다

명령이 끝나면 셸에 종료 코드가 남고, 스크립트는 이것으로 성공과 실패를 가린다. 그런데 curl의 기준은 "응답을 받았는가"다.

```bash
curl -s -o /dev/null https://example.com/nope; echo "exit $?"
curl -sS --fail-with-body -o /dev/null https://example.com/nope; echo "exit $?"
```

```
exit 0
curl: (22) The requested URL returned error: 404
exit 22
```

- 기본 동작에서는 404든 500이든 응답만 받으면 `0`
- `--fail`(`-f`)이나 `--fail-with-body`를 붙이면 400 이상에서 `0`이 아닌 값으로 끝남. 뒤의 것은 오류 본문도 보여 줌
- 응답을 아예 받지 못하면 옵션과 상관없이 실패. 그림의 6, 7, 28 같은 번호로 막힌 단계를 알 수 있음

### 서버 하나를 골라 보내기: `--resolve`

같은 도메인 뒤에 서버가 여럿이거나, DNS를 바꾸기 전에 새 서버를 시험하고 싶을 때가 있다.

```bash
curl -v --resolve shop.example.com:443:203.0.113.10 https://shop.example.com/
```

- 이름 조회만 건너뛰고 `203.0.113.10`에 연결. `/etc/hosts`를 고치지 않아도 됨
- `Host` 헤더와 인증서 확인에는 여전히 `shop.example.com`을 씀
- 주소에 IP를 바로 적으면 이 둘이 모두 IP로 바뀌어, 다른 사이트가 나오거나 인증서 오류가 남

<br>

## 실무 적용을 생각해보면...

-> 배포 스크립트 끝에 `curl http://localhost:8080/health`를 넣어 두었는데, 서버가 503을 내는 동안에도 배포가 성공으로 끝나 버린 상황이다.
curl은 503이라는 응답을 잘 받았으니 `0`으로 끝났고, 스크립트는 그것을 정상으로 읽었다.
curl을 확인용으로 쓸 때는 **무엇을 실패로 볼지, 얼마나 기다릴지**를 옵션으로 직접 정해 줘야 한다.

### 배포 확인: 실패 기준, 재시도, 시간 제한을 함께 준다

```bash
curl -sS --fail --max-time 2 --retry 10 --retry-delay 3 --retry-connrefused \
  http://localhost:8080/actuator/health/readiness
```

- `--fail`: 503이면 실패로 끝나 스크립트가 멈춤
- `--retry`: 408, 429, 500, 502, 503, 504와 시간 초과일 때 다시 시도. 서버가 뜨는 동안의 503을 넘김
- `--retry-connrefused`: 아직 포트를 열지 않아 거절된 연결도 다시 시도. 기본으로는 하지 않음
- `--max-time`: 한 번의 시도에 쓸 시간. 정하지 않으면 응답 없는 서버 앞에서 스크립트가 오래 멈춤
- 주문처럼 두 번 실행되면 안 되는 요청에는 `--retry`를 붙이지 않기

### 502와 504: 프록시 앞과 뒤에서 한 번씩 부른다

- 밖에서는 502인데 앱 로그는 조용하다면, [앞의 프록시가 만든 응답](../web-infra/proxy-reverse-proxy.md)일 수 있음
- 먼저 도메인으로 부르고, 다음에는 프록시 서버 안에서 앱 서버의 주소로 바로 부르기. `curl -v -H 'Host: shop.example.com' http://10.0.2.10:8080/orders`
- 뒤의 것이 성공하면 프록시의 설정이나 타임아웃을, 실패하면 앱 서버나 그 사이의 방화벽을 봄
- 바로 거절되면(7) 포트가 열려 있지 않은 것이고, 한참 멈췄다가 끝나면(28) 보안 그룹이 패킷을 버리고 있을 가능성이 큼
- [로드 밸런서](../l4-transport/load-balancer.md) 뒤의 서버가 여러 대면 한 대씩 불러서 이상한 서버를 찾기

### 415와 400: 화면에서는 되는데 curl로는 안 될 때

- `-d`만 쓰면 `Content-Type`이 폼 형식이라, `@RequestBody`로 JSON을 받는 Spring 컨트롤러는 `415`로 거절
- `-v`의 `>` 줄에서 `Content-Type`부터 확인하고 `--json`으로 바꾸기
- 그래도 다르면 브라우저 개발자 도구의 네트워크 탭에서 "cURL로 복사"를 눌러, 실제로 나간 요청과 비교
- 헤더를 하나씩 지워 가며 다시 보내면 어느 헤더가 결과를 바꾸는지 드러남

### 토큰과 인증서: 명령에 남기지 않고, 검증은 끄지 않는다

- 명령에 적은 토큰은 셸 기록에 남고, 실행하는 동안 같은 서버의 다른 사용자에게 보일 수 있음
- 헤더를 파일에 적고 `-H @auth.txt`로 읽기. 파일은 나만 읽을 수 있게 권한을 줄이고 저장소에 올리지 않기
- `-v` 출력이나 "cURL로 복사"한 명령을 공유할 때는 `Authorization`과 `Cookie`를 지우기
- 인증서 오류(60)를 `-k`로 넘기면 상대가 진짜인지 확인하지 않게 됨. 사내 인증서라면 `--cacert`로 CA 파일을 알려 주기

배운 것을 정리하자면, curl은 이름 조회부터 응답까지의 단계를 하나씩 드러내는 도구이고, `-v`는 어디까지 갔는지를, `-w`는 어디서 시간이 걸렸는지를, 종료 코드는 어디서 막혔는지를 알려 준다.

API가 이상하게 답하거나 느리다는 말을 들으면, 코드를 열기 전에 같은 요청을 curl로 다시 만들어 막힌 단계와 느린 구간을 찾고, 프록시 앞뒤로 나눠 불러서 손볼 곳을 한 군데로 좁힌다. 명령을 치기 전에 "지금 알고 싶은 것이 연결인가, 시간인가, 응답의 내용인가"를 정해 두면 붙일 옵션도 따라서 정해진다.
