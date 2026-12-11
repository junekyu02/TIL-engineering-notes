# HTTP 알아보기

> **HTTP는 클라이언트가 요청을 보내고 서버가 응답하는 방식을 정한 애플리케이션 계층의 규칙이다. 메시지 하나에 필요한 정보를 모두 담고 누구나 같은 뜻으로 읽게 해서, 브라우저와 서버, 그 사이의 로드 밸런서와 캐시가 서로의 속을 몰라도 함께 일한다.**

서버 로그에는 아무것도 없는데 사용자는 502를 본다. 컨트롤러에 닿지도 않은 요청이 400으로 돌아온다. 접속 기록의 IP가 전부 로드 밸런서의 것이다.
셋 다 애플리케이션 코드만 봐서는 이유를 찾기 어렵다. 요청과 응답이 **어떤 모양으로, 누구를 거쳐** 오가는지를 알아야 풀린다.
그 모양을 정한 것이 HTTP다.

### HTTP: 애플리케이션이 주고받는 말의 규칙

프로토콜은 서로 다른 프로그램이 통신하려고 맞춘 약속이다. HTTP는 그 가운데 "무엇을 달라", "여기 있다"를 표현하는 약속이다.

- **자리**: [애플리케이션 계층](../basics/osi-7-tcp-ip-4.md)이다. 데이터를 상대 프로그램까지 나르는 일은 아래의 TCP나 QUIC에 맡기고, HTTP는 나른 내용의 뜻만 정한다.
- **싣는 것**: 처음에는 HTML 문서만 실었다. 본문의 종류를 알리는 `Content-Type` 헤더가 생기면서 이미지, 영상, JSON까지 바이트로 된 것이면 무엇이든 싣게 됐다.
- **쓰는 곳**: 브라우저와 서버 사이뿐 아니라 모바일 앱, 서버끼리의 API 호출에도 쓴다.

### Request-Response: 클라이언트가 먼저 묻는다

HTTP의 대화는 늘 요청으로 시작하고 응답으로 끝난다.

- **클라이언트**: 연결을 맺고 요청을 보내는 쪽이다. 브라우저, 앱, `curl`이 여기에 든다.
- **서버**: 요청을 기다리다가 처리하고 응답하는 쪽이다.

이 구분은 기계가 아니라 **그 연결에서 맡은 역할**이다. 주문 서버는 브라우저에게는 서버지만, 결제 서버를 부를 때는 클라이언트다.

역할을 나누면 양쪽이 따로 발전할 수 있다. 서버가 자바에서 다른 언어로 바뀌어도 응답의 모양이 같으면 클라이언트는 모른다. 대신 **서버가 먼저 말을 걸 수 없다.** 새 소식이 있어도 클라이언트가 물어야 알려 줄 수 있다.

### HTTP Message: 시작 줄, 헤더, 빈 줄, 본문

요청도 응답도 같은 모양이다. 주문 42번을 조회하는 요청이 로드 밸런서를 거쳐 서버까지 다녀오는 모습이다.

![주문 조회 요청과 응답이 로드 밸런서를 거쳐 오가는 흐름](images/http-overview-message-flow.svg)

| 칸 | 요청 | 응답 |
|---|---|---|
| 시작 줄 | 메서드, 대상, 버전 (`GET /orders/42 HTTP/1.1`) | 버전, 상태 코드, 이유 문구 (`HTTP/1.1 200 OK`) |
| 헤더 | 받을 사이트, 원하는 형식, 인증 같은 부가 정보 | 본문의 종류와 길이, 캐시 여부 같은 부가 정보 |
| 빈 줄 | 헤더가 끝났다는 표시 | 같다 |
| 본문 | 보낼 데이터. 조회에는 보통 없다 | 결과 데이터 |

본문의 길이를 헤더에 적는 데는 이유가 있다. [TCP는 메시지의 경계를 모르고](../l4-transport/tcp-vs-udp.md) 이어진 바이트만 넘긴다. 소켓에서 한 번 읽었다고 요청 하나가 온전히 왔다는 보장이 없다.
그래서 받는 쪽은 빈 줄까지 읽어 헤더를 끊고, `Content-Length`에 적힌 만큼 더 읽어 본문을 끊는다. 길이를 미리 모르면 `Transfer-Encoding: chunked`로 조각마다 크기를 적어 보내고, 크기가 0인 조각으로 끝을 알린다.

### HTTP의 특징

- **무상태**: 요청 하나만 보고 그 뜻을 알 수 있어야 한다. 서버는 앞의 요청을 기억해 줄 의무가 없다. 다음 글 "Stateful과 Stateless"에서 다룬다.
- **공통된 인터페이스**: 대상이 주문이든 이미지든 `GET`은 조회이고 `404`는 없다는 뜻이다. 서버의 내부가 어떻게 생겼는지는 드러나지 않는다.
- **확장성**: 헤더를 더하면 기능이 늘어난다. 쿠키, 캐시, 인증이 모두 헤더로 붙었다. 양쪽이 뜻을 맞추면 새 헤더를 만들어 써도 된다.
- **중개자**: 클라이언트와 서버 사이에 프록시, 로드 밸런서, CDN이 끼어들 수 있다.

앞의 셋이 있어서 마지막이 가능하다. 메시지 하나에 필요한 정보가 다 있고 뜻이 공통이니, 중간의 장비가 애플리케이션을 몰라도 경로를 보고 서버를 고르고, `GET`의 응답을 캐시에 둘 수 있다.
그림에서 로드 밸런서는 바이트를 그대로 흘려보내지 않는다. **연결 1에서 요청을 읽고, 연결 2로 새 요청을 보낸다.** 그래서 헤더를 붙이거나 고칠 수 있다.

### HTTP 버전: 뜻은 그대로, 나르는 방식이 바뀐다

| 버전 | 메시지의 모양 | 아래 계층 | 풀려고 한 것 |
|---|---|---|---|
| HTTP/1.1 | 사람이 읽는 글자 | TCP | 연결을 다시 쓰고, 호스트를 구분한다 |
| HTTP/2 | 이진 프레임 | TCP | 연결 하나에 여러 요청을 섞어 보낸다 |
| HTTP/3 | 이진 프레임 | QUIC(UDP 위) | 패킷 하나를 잃어도 다른 요청은 멈추지 않는다 |

메서드, 상태 코드, 헤더의 뜻은 세 버전이 같다. 그래서 컨트롤러 코드를 고치지 않고도 버전을 올릴 수 있다. 클라이언트와 로드 밸런서는 HTTP/2로, 로드 밸런서와 서버는 HTTP/1.1로 말하는 것도 된다. 버전마다의 차이는 "HTTP/1.1, HTTP/2, HTTP/3" 글에서 다룬다.

### HTTP, WebSocket, gRPC: 무엇을 얻고 무엇을 내주나

| | HTTP API(JSON) | WebSocket | gRPC |
|---|---|---|---|
| 대화 방식 | 요청마다 응답 하나 | 연결 뒤 양쪽이 아무 때나 보낸다 | 함수 호출처럼. 스트리밍도 된다 |
| 얻는 것 | 어떤 클라이언트든 붙고, 캐시와 프록시를 그대로 쓴다 | 서버가 먼저 보낼 수 있다 | 스키마로 형식을 맞추고, 이진 형식이라 작다 |
| 내주는 것 | 서버가 먼저 말하지 못하고, 요청마다 헤더가 붙는다 | 연결을 계속 들고 있어야 하고, 메시지의 뜻을 직접 정해야 한다 | 전용 코드가 필요하고, 브라우저에서는 gRPC-Web을 거친다 |
| 맞는 곳 | 공개 API, 일반적인 조회와 변경 | 채팅, 실시간 시세 | 서버끼리의 잦은 호출 |

WebSocket은 HTTP 요청으로 시작해 연결의 쓰임을 바꾸고, gRPC는 HTTP/2 위에서 돈다. 둘 다 HTTP를 버린 것이 아니라 **HTTP가 깔아 둔 길을 빌려 쓴다.**

### 직접 확인

HTTP/1.1은 글자라서 손으로 쓸 수 있다. `nc`는 TCP 연결만 맺어 주고 HTTP는 모르는 도구다. 여기에 요청을 글자로 흘려 넣고, 응답에서 시작 줄과 헤더 둘, 본문의 앞부분만 추렸다.

```bash
(printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n'; sleep 1) | nc example.com 80 \
  | tr -d '\r' | sed -n '1p;/^Content-Type/p;/^Transfer/p;/^$/,/<title/p' | cut -c1-60
```

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Transfer-Encoding: chunked

241
<!doctype html><html lang=en><head><meta charset=utf-8><link

0
```

빈 줄 뒤의 `241`은 본문이 아니라 첫 조각의 크기(16진수)이고, 끝의 `0`이 "여기까지"라는 표시다. 이번에는 `Host` 줄을 빼고 보낸다.

```bash
(printf 'GET / HTTP/1.1\r\nConnection: close\r\n\r\n'; sleep 1) | nc example.com 80 | head -1
```

```
HTTP/1.1 400 Bad Request
```

TCP 연결은 똑같이 맺어졌고 바이트도 도착했다. 그런데 HTTP/1.1은 `Host`를 반드시 적게 했고, 서버는 규칙에 어긋난 메시지를 거절했다. **연결이 되는 것과 말이 통하는 것은 다른 문제다.**

### 확장: 실무에서는

스프링으로 컨트롤러를 짜면 HTTP 메시지를 직접 읽을 일은 드물다. 톰캣이 바이트를 읽어 요청 객체로 바꿔 주기 때문이다. 그래서 그 앞에서 생긴 일은 컨트롤러에서 보이지 않는다.

- **5xx를 보면 누가 만든 응답인지부터 가린다.** 502와 504는 로드 밸런서가 만들었을 수 있다. AWS 문서는 서버가 연결을 끊거나 응답이 규칙에 어긋나면 502, 유휴 제한 시간 안에 답하지 않으면 504를 ALB가 낸다고 적는다. 애플리케이션 로그에 흔적이 없으면 로드 밸런서의 로그와 지표로 올라가 본다.
- **클라이언트의 IP는 헤더에서 읽는다.** 서버와 연결을 맺은 것은 로드 밸런서라서, 소켓의 상대 주소는 로드 밸런서의 것이다. ALB는 원래 IP를 `X-Forwarded-For`에 적어 준다. 스프링 부트 3에서는 `server.forward-headers-strategy`로 이 헤더를 반영하게 한다(최신 문서에는 `server.request.header.forwarded.strategy`로 나온다). 다만 헤더는 누구나 써 보낼 수 있으니, 내가 관리하는 프록시가 붙인 값만 믿어야 한다.
- **헤더에도 크기 한도가 있다.** 쿠키나 토큰이 커지면 멀쩡하던 요청이 컨트롤러에 닿기 전에 거절된다. 톰캣은 시작 줄과 헤더를 합쳐 기본 8KB까지 받고, Nginx는 헤더 한 줄이 버퍼 하나(기본 8KB)를 넘으면 400을 낸다. 톰캣은 한도만큼의 메모리를 요청마다 잡으므로, `server.max-http-request-header-size`를 올리기 전에 헤더에 싣는 것부터 줄인다.
- **다른 서버를 부를 때는 응답을 얼마나 기다릴지 정한다.** HTTP는 응답이 언제까지 와야 하는지를 정해 주지 않는다. 자바의 `HttpClient`는 요청에 `timeout`을 주지 않으면 끝없이 기다린다. 상대가 멈추면 기다리는 스레드가 쌓여 내 서버도 멈추니, 연결과 응답의 제한 시간을 함께 둔다.

그래서 API는 **HTTP와 JSON으로 시작하고, 막히는 이유가 분명할 때 WebSocket이나 gRPC로 옮기는** 편이 맞다고 본다. 로드 밸런서, 캐시, 모니터링 도구가 이미 HTTP를 알아듣는 것이 처음에는 가장 큰 이득이다.

### 참고 자료

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html)
- [Evolution of HTTP - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Evolution_of_HTTP)
- [FAQ - gRPC](https://grpc.io/docs/what-is-grpc/faq/)
- [Troubleshoot your Application Load Balancers - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [HTTP headers and Application Load Balancers - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/x-forwarded-headers.html)
- [Embedded Web Servers - Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/how-to/webserver.html)
- [The HTTP Connector - Apache Tomcat 10.1](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html)
- [Module ngx_http_core_module - Nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [HttpRequest.Builder - Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html)
