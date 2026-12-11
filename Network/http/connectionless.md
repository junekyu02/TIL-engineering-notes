# 비연결성

> **비연결성은 응답을 보내면 연결을 끊어서, 서버가 놀고 있는 연결에 자원을 묶어 두지 않으려는 방식이다. 대신 요청마다 연결을 새로 맺는 시간이 든다. 그래서 HTTP/1.1부터는 연결을 유지하며 다시 쓰는 것이 기본이 됐고, 얼마나 유지할지를 정하는 일이 남았다.**

서버 코드는 1ms 만에 끝나는데 다른 서버를 부르는 호출은 매번 수십 ms가 걸린다. CPU는 한가한데 서버가 새 연결을 받지 못한다.
앞의 것은 연결을 너무 자주 새로 맺어서, 뒤의 것은 연결을 너무 많이 붙들고 있어서 생길 수 있다.
**연결을 언제 끊고 언제 다시 쓸 것인가**를 알아야 두 증상을 가를 수 있다.

### Connectionless: 응답하면 연결을 끊는다

[HTTP](http-overview.md)의 요청과 응답은 TCP 같은 연결 위로 오간다. 비연결성은 그 연결을 **요청 하나를 처리하는 동안만** 쓰는 방식이다.

- **동작**: 클라이언트가 연결을 맺고 요청을 보낸다. 서버는 응답을 보내고 연결을 닫는다. 다음 요청은 새 연결로 시작한다.
- **언제의 이야기인가**: HTTP/1.0까지의 기본 방식이다. 지금의 HTTP도 원리는 물려받았지만 기본 동작은 다르다. 아래에서 다룬다.

[무상태](stateful-stateless.md)와 자주 함께 나오지만 다른 말이다.

| | 묻는 것 | 예 |
|---|---|---|
| 비연결성 | 응답한 뒤에 **연결**을 남기는가 | 응답 뒤 TCP 연결을 닫는다 |
| 무상태 | 앞 요청의 **내용**을 기억하는가 | 같은 연결로 와도 요청마다 누구인지 다시 확인한다 |

그래서 연결을 계속 유지하는 지금의 HTTP도 여전히 무상태다. 연결이 남아 있다고 서버가 앞의 요청을 기억하는 것은 아니다.

### 왜 끊었나: 연결은 서버의 자원이다

연결 하나는 공짜가 아니다. 서버의 운영체제는 연결마다 소켓을 열고, 주고받을 데이터를 담을 버퍼와 순서 번호 같은 상태를 들고 있는다. 아무 말도 오가지 않아도 그대로다.

웹의 요청은 드문드문 온다. 페이지를 받은 사람은 한참 읽고 나서 다음 링크를 누른다. 사용자 3,000명이 평균 10초에 한 번 요청하고, 요청 하나를 처리하는 데 50ms가 걸린다고 계산해 보자.

- **모두 연결을 유지하면**: 서버는 연결 3,000개를 들고 있는다.
- **응답마다 끊으면**: 초당 300개의 요청이 50ms씩 머무르니, 한순간에 열려 있는 연결은 평균 15개다.

연결의 대부분은 놀고 있는 셈이다. 끊어 버리면 **같은 자원으로 훨씬 많은 사용자를 받을 수 있다.** 다만 이것은 요청이 고르게 올 때의 이야기다. 예매가 열리는 순간처럼 모두가 한꺼번에 누르면 동시에 처리할 요청 자체가 늘어나서, 끊는 것만으로는 버티지 못한다.

### 한계: 요청마다 핸드셰이크를 다시 한다

연결을 끊은 값은 다음 요청이 치른다.

- **왕복이 늘어난다**: [TCP 핸드셰이크](../l4-transport/handshake.md)에 왕복 한 번, HTTPS면 TLS 1.3 핸드셰이크에 또 한 번이 든다. 요청은 그다음에야 떠난다.
- **속도가 처음부터 다시 오른다**: TCP는 새 연결에서 조금만 보내 보고 양을 늘려 간다. 끊을 때마다 [이 과정](../l4-transport/congestion-control.md)이 되풀이된다.
- **요청의 수만큼 곱해진다**: 페이지 하나는 HTML, CSS, 자바스크립트, 이미지로 나뉘어 있어서 요청이 수십 번 나간다.

초기의 웹은 글로 된 문서 한 장이 전부라 이 비용이 크지 않았다. 페이지에 딸린 파일이 늘면서 아낀 자원보다 잃는 시간이 커졌다.

### Persistent Connection: 연결을 남겨 두고 다시 쓴다

![요청 세 개를 연결을 끊으며 보낼 때와 한 연결로 보낼 때의 시간](images/connectionless-timeline.svg)

왕복 한 번에 50ms가 걸린다고 보고 계산한 그림이다. 실제 데이터를 나르는 파란 칸은 세 개로 같은데, 위쪽은 핸드셰이크를 세 번 하고 아래쪽은 한 번만 한다.

- **기본값**: HTTP/1.1부터는 따로 말하지 않으면 연결을 유지한다. 이것을 지속 연결, 흔히 Keep-Alive라고 부른다.
- **끊고 싶을 때**: `Connection: close` 헤더를 보낸다. 이번 응답을 끝으로 닫자는 뜻이다.
- **놀고 있을 때**: 요청이 일정 시간 오지 않으면 닫는다. 이 시간을 유휴 타임아웃이라고 한다.

HTTP/1.1의 연결 하나로는 한 번에 요청 하나씩만 처리하는 것이 보통이라, 브라우저는 같은 서버에 연결을 여러 개 연다. HTTP/2와 HTTP/3은 연결 하나에 여러 요청을 섞어 보내서 연결의 수까지 줄인다.

### 끊기와 유지하기: 무엇을 얻고 무엇을 내주나

| | 응답마다 끊는다 | 유지하며 다시 쓴다 |
|---|---|---|
| 얻는 것 | 놀고 있는 연결에 자원을 쓰지 않는다 | 핸드셰이크가 사라져 다음 요청이 빠르다 |
| 내주는 것 | 요청마다 왕복이 더 들고, 연결을 맺고 닫는 일이 늘어난다 | 말이 없는 연결도 소켓과 메모리를 차지한다 |
| 맞는 곳 | 한 번 묻고 다시 오지 않는 클라이언트 | 같은 상대에게 거듭 요청하는 곳. 브라우저, 서버끼리의 호출 |

유휴 타임아웃은 둘 사이의 절충이다. 길게 잡으면 다시 쓸 기회가 늘지만 노는 연결이 쌓이고, 짧게 잡으면 반대가 된다.
한 가지가 더 따라온다. **서버가 노는 연결을 닫는 순간 클라이언트가 그 연결로 요청을 보낼 수 있다.** 서버는 한가한 연결을 닫았을 뿐인데 클라이언트에게는 실패한 요청이 된다. 양쪽의 시간을 어떻게 맞출지는 "HTTP Keep-Alive" 글에서 다룬다.

### 직접 확인

`curl`에 같은 주소를 세 번 주면 연결 하나를 다시 쓴다. `num_connects`는 그 요청 때문에 새로 맺은 연결의 수다.

```bash
U=https://example.com; W='new connections %{num_connects}  total %{time_total}s\n'
curl -s --http1.1 -w "$W" -o /dev/null $U -o /dev/null $U -o /dev/null $U
echo "--- Connection: close"
curl -s --http1.1 -H 'Connection: close' -w "$W" -o /dev/null $U -o /dev/null $U -o /dev/null $U
```

```
new connections 1  total 0.423359s
new connections 0  total 0.124863s
new connections 0  total 0.094579s
--- Connection: close
new connections 1  total 0.276089s
new connections 1  total 0.458306s
new connections 1  total 0.522772s
```

- 위쪽은 첫 요청만 연결을 맺었다. 둘째부터는 새 연결이 0개고, 걸린 시간도 줄었다.
- 아래쪽은 `Connection: close`를 붙여 매번 끊었다. 세 번 모두 새로 맺었고, **둘째, 셋째가 되어도 빨라지지 않았다.** 핸드셰이크를 매번 다시 하기 때문이다.

맥에서 한 번 잰 값이라 네트워크 상태에 따라 숫자가 크게 흔들린다. 볼 것은 초 단위의 값이 아니라 새로 맺은 연결의 수와, 둘째 요청부터 벌어지는 차이다.

### 확장: 실무에서는

서버는 요청을 받을 때는 연결을 붙들리는 쪽이고, 다른 서버를 부를 때는 연결을 다시 써야 하는 쪽이다. 두 자리를 나눠서 본다.

- **리눅스에서 연결 하나는 파일 디스크립터 하나다.** 프로세스가 열 수 있는 수에는 한도가 있고, 다 차면 `accept()`가 `Too many open files`로 실패한다. CPU와 메모리가 남아도 새 연결을 받지 못한다. `ls /proc/<PID>/fd | wc -l`로 지금 수를, `/proc/<PID>/limits`로 한도를 본다. 한도를 올리기 전에 노는 연결이 왜 쌓였는지부터 찾는다.
- **톰캣에서는 연결의 수와 스레드의 수가 따로다.** 기본값은 연결 8,192개, 스레드 200개다. 다음 요청을 기다리는 동안에는 스레드를 잡지 않아서 노는 연결이 많아도 일할 스레드는 남는다. 그래도 연결의 한도는 차지하니, 클라이언트가 많으면 `server.tomcat.keep-alive-timeout`을 줄여 빨리 놓아준다. 이 값을 정하지 않으면 연결 타임아웃 값을 그대로 쓴다.
- **다른 서버를 부르는 클라이언트 객체는 한 번 만들어 같이 쓴다.** 자바의 `HttpClient`는 인스턴스마다 연결 풀을 따로 갖는다. 요청할 때마다 새로 만들면 남겨 둔 연결을 쓸 수 없어서, 코드는 HTTP/1.1인데 동작은 비연결이 된다. 스프링에서는 빈으로 등록해 두고 주입받는다.
- **Nginx와 서버 사이도 확인한다.** 클라이언트와는 연결을 유지해도 뒤쪽 서버와는 매번 새로 맺고 있을 수 있다. Nginx 1.29.7 전에는 뒤쪽으로 HTTP/1.0을 쓰는 것이 기본이었다. 그 전 버전이라면 `proxy_http_version 1.1`을 주고 `Connection` 헤더를 비운 다음, `upstream`에 `keepalive`를 적어야 연결을 다시 쓴다.

그래서 **서버끼리의 호출은 연결을 유지하고, 불특정 다수를 받는 바깥쪽은 유휴 시간을 짧게 잡는** 편이 맞다고 본다. 서버끼리는 상대가 몇 안 되고 요청이 잦아 다시 쓸 일이 많지만, 바깥의 사용자는 수가 많고 언제 다시 올지 모른다.

### 참고 자료

- [RFC 1945: HTTP/1.0](https://www.rfc-editor.org/rfc/rfc1945.html)
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
- [Connection management in HTTP/1.x - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Connection_management_in_HTTP_1.x)
- [curl man page: --write-out](https://curl.se/docs/manpage.html)
- [accept(2) - Linux manual page](https://man7.org/linux/man-pages/man2/accept.2.html)
- [getrlimit(2) - Linux manual page](https://man7.org/linux/man-pages/man2/getrlimit.2.html)
- [The HTTP Connector - Apache Tomcat 10.1](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html)
- [Common Application Properties - Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/appendix/application-properties/index.html)
- [HttpClient - Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.html)
- [Module ngx_http_upstream_module - Nginx](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [Module ngx_http_proxy_module - Nginx](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
