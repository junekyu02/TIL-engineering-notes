# 브라우저에 주소를 입력하면 일어나는 일

> **주소를 IP로 바꾸고(DNS), 연결을 맺고(TCP, TLS), 요청을 보내 응답을 받고(HTTP), 받은 문서를 화면으로 그린다(렌더링).**

웹 요청 하나에는 네트워크의 거의 모든 층이 한 번씩 등장한다. 그래서 이 흐름은 네트워크 공부의 지도가 된다.
"접속이 안 된다", "사이트가 느리다"는 문제도 이 단계 가운데 한 곳에서 생긴다. **단계를 알아야 어디서 막혔는지 좁힐 수 있다.**

### 주소 한 줄에 담긴 것

`https://example.com:443/docs/guide?lang=ko`를 입력했다고 하자. 브라우저는 먼저 이 한 줄을 나눈다.

| 부분 | 값 | 뜻 |
|---|---|---|
| 스킴 | `https` | 어떤 규칙으로 말할 것인가. https는 HTTP를 TLS로 암호화한다 |
| 호스트 | `example.com` | 누구에게 보낼 것인가. 아직 IP 주소가 아니다 |
| 포트 | `443` | 그 서버의 어느 프로그램인가. 생략하면 http는 80, https는 443이다 |
| 경로와 쿼리 | `/docs/guide?lang=ko` | 무엇을 달라고 할 것인가 |

호스트는 사람이 읽는 이름이고, 패킷은 IP 주소로만 간다. 그래서 첫 일은 이름을 주소로 바꾸는 것이다.

### 전체 흐름

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant D as DNS 리졸버
    participant S as 서버
    B->>B: 1. URL 해석
    B->>D: 2. 이 도메인의 IP는?
    D-->>B: IP 주소
    B->>S: 3. TCP 연결
    B->>S: 4. TLS 핸드셰이크
    B->>S: 5. HTTP 요청
    S-->>B: 6. HTTP 응답
    B->>B: 7. 렌더링
```

2~4번은 **요청을 보내기 위한 준비**다. 서버가 실제로 일하는 것은 5번을 받은 뒤다.

### 이름을 주소로 바꾼다: DNS

- 가까운 캐시부터 찾는다. 브라우저 캐시, OS 캐시, 그다음이 DNS 리졸버다. **캐시에 있으면 질의가 나가지 않는다.**
- 리졸버도 모르면 대신 물어 온다. 루트 서버에 `.com`을 맡은 서버를 묻고, 그 서버에 `example.com`을 맡은 서버를 묻고, 거기서 IP 주소를 받는다.
- 리졸버의 주소는 보통 내가 정하지 않는다. 네트워크에 붙을 때 DHCP가 내 IP와 함께 알려 준다.

### 연결을 맺는다: TCP와 TLS

- 브라우저는 OS의 소켓으로 `IP:443`에 연결을 요청한다. TCP는 **3-way 핸드셰이크**로 연결을 맺는다. 데이터를 보내기 전에 왕복이 한 번 든다.
- https면 그 위에서 **TLS 핸드셰이크**를 한다. 서버의 인증서를 검증하고 암호화에 쓸 키를 합의한다. TLS 1.3은 왕복 한 번이다.
- HTTP/3은 이 둘을 합친다. TCP 대신 QUIC을 쓰고, QUIC은 연결과 키 합의를 한 번에 한다.

### 요청을 보내고 응답을 받는다: HTTP

연결 위로 오가는 것은 글자로 된 메시지다. `curl -v`로 실제 메시지를 본다.

```bash
curl -sv --http1.1 -o /dev/null https://example.com 2>&1 | grep -E '^> (GET|Host)|^< (HTTP|Content-Type)'
```

```
> GET / HTTP/1.1
> Host: example.com
< HTTP/1.1 200 OK
< Content-Type: text/html; charset=utf-8
```

- 요청의 첫 줄은 메서드와 경로다. **`Host` 헤더가 있어서 IP 하나에 여러 사이트를 올릴 수 있다.**
- 응답은 상태 코드와 헤더가 먼저 오고, 본문(HTML)이 뒤따른다.
- 이 메시지는 TCP 세그먼트, IP 패킷, 프레임에 차례로 싸여서 간다. 서버는 받은 것을 바깥부터 벗겨 내고, 마지막에 남은 메시지를 읽는다.
- "서버"는 한 대가 아니다. 보통 로드 밸런서, 웹 서버, 애플리케이션, DB를 거쳐 응답이 만들어진다.

### 화면에 그린다: 렌더링

브라우저가 받는 것은 페이지가 아니라 **HTML 문서 하나**다. HTML을 읽어 DOM을 만들고, CSS와 합쳐 배치를 계산한 뒤 그린다.
읽다가 CSS, JS, 이미지를 만나면 요청이 또 나간다. 페이지 하나에 요청이 수십 번 나가는 이유다.
같은 서버에서 받는 것이면 DNS 결과가 캐시에 있고 연결도 재사용한다. 요청과 응답만 오간다.

### 직접 확인

curl은 단계별 시각을 찍어 준다. 값은 구간이 아니라 **시작부터 잰 누적 시간(초)**이다.

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  first byte %{time_starttransfer}\n' https://example.com
```

```
dns 0.001920  tcp 0.041630  tls 0.093815  first byte 0.145675
```

앞의 값을 빼서 구간으로 나누면 아래와 같다.

![구간별로 나눈 요청 시간](images/browser-request-flow-timing.svg)

맥에서 한 번 잰 값이다. DNS가 2ms로 짧은 것은 앞에서 같은 도메인을 조회해서 캐시에서 답이 나왔기 때문으로 보인다.

### 확장: 실무에서는

이 흐름은 "느리다", "가끔 끊긴다"를 **구간으로 나눠 보는 틀**로 쓰인다.

| 구간 | 실무에서 나타나는 모습 | 손대는 곳 |
|---|---|---|
| DNS | 서버 IP를 바꿨는데 한동안 옛 주소로 요청이 온다 | 레코드의 TTL이다. 길면 질의가 줄지만 바뀐 주소가 늦게 퍼진다. Route 53 문서는 쓰고 있는 레코드를 바꾸기 전에 TTL부터 줄이라고 한다 |
| TCP, TLS | 서버 코드를 고쳐도 줄지 않는 지연이 있다 | 거리와 횟수다. CDN으로 사용자와 가까운 곳에서 연결을 받고, 연결을 재사용해 핸드셰이크 횟수를 줄인다 |
| 연결 재사용 | 로드 밸런서 뒤에서 가끔 502가 난다 | 유휴 시간 설정이다. AWS 문서는 502의 원인 가운데 하나로, 대상 서버의 keep-alive 시간이 로드 밸런서의 유휴 제한 시간보다 짧은 경우를 든다 |
| 요청 → 첫 바이트 | 이 구간만 길다 | 애플리케이션과 DB다 |

- 시작부터 첫 바이트까지의 누적 시간을 **TTFB**라 한다. DNS, 연결, TLS가 모두 들어 있다. web.dev는 0.8초 이하를 좋은 값으로 본다.
- **서버 개발자가 코드로 줄일 수 있는 것은 마지막 구간이다.** 앞의 구간은 인프라의 배치와 설정으로 줄인다.
- 그래서 느린 요청을 볼 때는 구간부터 나누는 것이 순서라고 본다. 나누지 않으면 고쳐도 줄지 않는 곳을 고치게 된다.

### 참고 자료

- [Populating the page: how browsers work - MDN](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work)
- [Inside look at modern web browser (part 2) - Chrome for Developers](https://developer.chrome.com/blog/inside-browser-part2)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [curl man page: --write-out](https://curl.se/docs/manpage.html)
- [Time to First Byte (TTFB) - web.dev](https://web.dev/articles/ttfb)
- [Optimize Time to First Byte - web.dev](https://web.dev/articles/optimize-ttfb)
- [Troubleshoot your Application Load Balancers - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [Values specific for simple records - Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-basic.html)
