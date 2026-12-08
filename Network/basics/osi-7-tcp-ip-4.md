# OSI 7계층과 TCP/IP 4계층

> **네트워크 계층은 통신을 층으로 나눠 층마다 한 가지 일만 맡긴 것이다. 실제 인터넷은 TCP/IP 4계층으로 돌아가고, OSI 7계층은 층을 부르는 번호로 남았다.**

통신을 프로그램 하나가 전부 맡는다면, 랜선이 와이파이로 바뀔 때 웹 브라우저까지 고쳐야 한다.
층으로 나누면 각 층은 **바로 아래층이 해 주는 일만 믿고** 자기 일만 한다. 아래층이 바뀌어도 위층은 그대로다.
"L4 로드 밸런서", "3계층 장비"처럼 이 층의 번호가 그대로 장비와 제품의 이름이 된다.

### 일곱 층과 네 층

| OSI 7계층 | 맡은 일 | 보는 값 | 예 | TCP/IP 4계층 |
|---|---|---|---|---|
| 7 응용 | 프로그램끼리 주고받는 규칙 | URL, 헤더 | HTTP, DNS | 응용 |
| 6 표현 | 데이터를 적는 형식 | | JSON, 문자 인코딩 | 응용 |
| 5 세션 | 대화의 시작과 끝 | | | 따로 없다 |
| 4 전송 | **프로그램에서 프로그램까지** 전달 | 포트 | TCP, UDP | 전송 |
| 3 네트워크 | **호스트에서 호스트까지** 길 찾기 | IP 주소 | IP, ICMP | 인터넷 |
| 2 데이터 링크 | **바로 옆 장치까지** 전달 | MAC 주소 | 이더넷, 와이파이 | 링크 |
| 1 물리 | 비트를 전기, 빛, 전파로 바꾼다 | 비트 | 케이블, 광섬유 | 링크 |

- **2, 3, 4계층은 맡는 거리가 다르다.** 그래서 주소도 MAC, IP, 포트로 따로 있다.
- TCP/IP의 응용 계층을 흔히 OSI의 5~7이라고 묶는다. RFC 1122는 표현과 응용을 합친 것에 가깝다고 적는다. 세션의 일은 TCP와 응용 프로토콜이 나눠 맡는다.
- 링크를 물리와 데이터 링크로 나눠 TCP/IP를 5계층으로 그린 자료도 있다.

### 요청 하나가 층을 지나는 길

![내 PC에서 서버까지 요청이 층을 오르내리는 길](images/osi-7-tcp-ip-4-path.svg)

웹 요청이 스위치와 라우터를 거쳐 서버에 닿는 길이다. 장치마다 올라가는 높이가 다르다.

- 내 PC는 HTTP 요청을 위에서 아래로 내리며 층마다 자기 헤더를 붙인다. 서버는 올리며 하나씩 뗀다. 이것이 캡슐화다.
- 스위치는 2계층까지만 열어 MAC을 보고, 라우터는 3계층까지 열어 IP를 보고 넘긴다. **몇 계층 장비인지는 어디까지 열어 보느냐로 정해진다.**
- 포트와 HTTP는 양 끝에서만 읽는다. 중간 장치는 안에 든 것이 웹인지 메일인지 몰라도 된다.

### 모델이 두 개인 이유

| | OSI 7계층 | TCP/IP 4계층 |
|---|---|---|
| 만든 곳 | 국제표준화기구(ISO) | 미 국방부 연구망(ARPA)에서 시작한 인터넷 쪽 사람들 |
| 출발점 | 모델을 먼저 정하고 프로토콜을 채우려 했다 | 돌아가는 프로토콜이 먼저 있었다 |
| 지금 쓰임 | 번호와 용어 | 실제 통신 |

1980년대 중반까지는 OSI가 세계 표준이 될 것처럼 보였다. 그러나 여러 나라와 회사가 합의하는 동안 늦어졌고, 1990년대 초에는 이미 돌아가던 TCP/IP가 자리를 잡았다.
프로토콜은 밀려났지만 번호는 남았다. **구현은 TCP/IP인데 부를 때는 OSI 번호를 쓴다.** TCP/IP 모델에는 7계층이 없는데 "L7"이라고 하는 이유다.

### 층에 딱 맞지 않는 것들

- **TLS**는 순서대로 빠짐없이 오는 전송만 있으면 되고 위에 어떤 응용이 와도 된다. 4계층과 7계층 사이에 끼어 있어 번호 하나로 부르기 어렵다.
- **QUIC**은 UDP 위에서 TCP가 하던 일과 TLS의 일을 함께 한다. 나눠 두면 연결과 암호화를 따로 맺느라 왕복이 늘어서 합친 것이다.

RFC 1122도 층을 엄격하게 나누는 것은 불완전한 모델이라고 적는다. **계층은 지켜야 할 법이 아니라 설명하는 도구다.**

### 직접 확인

일부러 실패하는 요청을 보내 어느 층에서 멈추는지 본다. 앞의 숫자가 HTTP 상태 코드이고, 응답을 못 받으면 `000`이다.

```bash
for u in https://no-such-host.invalid http://127.0.0.1:1 https://example.com:80 https://example.com/none; do
  curl -s -m 5 -o /dev/null -w '%{http_code} ' "$u"; echo "exit=$? $u"
done
```

```
000 exit=6 https://no-such-host.invalid
000 exit=7 http://127.0.0.1:1
000 exit=35 https://example.com:80
404 exit=0 https://example.com/none
```

- `6`은 이름을 IP로 바꾸지 못한 것(7계층의 DNS), `7`은 연결(4계층 이하)을 맺지 못한 것, `35`는 연결은 됐는데 TLS에서 막힌 것이다.
- 마지막은 `404`인데 종료 코드가 `0`이다. **HTTP 오류 응답이 왔다는 것은 그 아래층이 모두 통했다는 뜻이다.**

### 확장: 실무에서는

계층 번호는 **"이 장비가 무엇까지 볼 수 있나"** 를 말한다. 보지 못하는 값으로는 나눌 수도 막을 수도 없다.

- **로드 밸런서**: AWS의 NLB는 4계층이라 IP와 포트로 대상을 고르고, TCP 연결 하나를 끝까지 한 대상에 보낸다. ALB는 7계층이라 호스트 이름, 경로, 헤더로 요청을 나눈다.
- **gRPC가 한 파드에 몰리는 문제**: gRPC는 HTTP/2 연결 하나에 요청을 모두 싣는다. 쿠버네티스의 기본 분산은 연결 단위라서, 파드를 늘려도 그 연결의 요청은 처음 고른 하나로만 간다. 쿠버네티스 블로그는 요청 단위로 나누는 L7 프록시(Linkerd)를 해법으로 든다.
- **접근 제어**: 쿠버네티스 NetworkPolicy는 3, 4계층의 규칙이다. "이 파드의 8080 포트만 허용"은 되지만 TLS에 관한 규칙은 안 된다. 문서는 그 일에 서비스 메시나 인그레스 컨트롤러를 쓰라고 한다.

그래서 **URL이나 헤더로 나눠야 하거나 요청이 긴 연결 하나에 몰리면 L7, 아니면 L4**를 고르는 편이 맞다고 본다. L7은 내용을 볼 수 있는 대신 요청마다 HTTP를 풀어 읽는 일이 더해진다.

### 참고 자료

- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [ITU-T X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
- [What is the OSI Model? - AWS](https://aws.amazon.com/what-is/osi-model/)
- [OSI: The Internet That Wasn't - IEEE Spectrum](https://spectrum.ieee.org/osi-the-internet-that-wasnt)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html), [RFC 9000: QUIC](https://www.rfc-editor.org/rfc/rfc9000.html)
- [curl man page: Exit codes](https://curl.se/docs/manpage.html)
- [What is a Network Load Balancer? - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Listener rule conditions - Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html)
- [gRPC Load Balancing on Kubernetes without Tears - Kubernetes Blog](https://kubernetes.io/blog/2018/11/07/grpc-load-balancing-on-kubernetes-without-tears/)
- [Network Policies - Kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
