# 3-way, 4-way 핸드셰이크

> **TCP는 세 번 주고받아 연결을 맺고, 네 번 주고받아 닫는다. 맺을 때 세 번인 것은 양쪽이 자기 시작 번호를 알리고 확인까지 받아야 하기 때문이고, 닫을 때 네 번인 것은 두 방향을 따로 닫기 때문이다. 먼저 닫은 쪽은 TIME_WAIT으로 남아 뒷정리를 기다린다.**

서버가 꺼져 있지도 않은데 연결이 몇십 초씩 걸리다 실패한다. 트래픽은 늘지 않았는데 `CLOSE_WAIT`이 계속 쌓인다. 새 연결을 만들려는데 쓸 포트가 없다고 한다.
셋 다 **연결을 맺고 닫는 과정의 어느 단계에서 멈췄는가**로 풀리는 증상이다.
단계마다 이름이 붙은 상태가 있어서, 과정을 알면 `netstat`에 찍힌 한 단어로 어디가 막혔는지 읽을 수 있다.

### 연결은 양쪽이 기억하는 상태다

TCP 연결은 두 컴퓨터 사이에 실제로 이어진 선이 아니다. **양 끝의 운영체제가 상대에 대해 기억하는 정보**다.
상대의 IP와 포트, 어디까지 보냈고 어디까지 받았는지를 나타내는 순서 번호가 여기에 든다.

핸드셰이크는 이 기억을 맞추고 지우는 절차다. TCP 헤더의 플래그(1비트짜리 표시)로 뜻을 전한다.

| 플래그 | 뜻 |
|---|---|
| SYN | 내 순서 번호는 여기서 시작한다 |
| ACK | 네가 보낸 것을 이 번호 앞까지 받았다 |
| FIN | 나는 더 보낼 것이 없다 |
| RST | 이 연결은 없던 것으로 한다 |

### 3-way: 시작 번호를 주고받고 확인받는다

[TCP는 바이트마다 순서 번호를 매긴다](tcp-vs-udp.md). 그 번호는 0이 아니라 연결마다 다르게 고른 값에서 시작한다. 이것을 초기 순서 번호라고 한다.
서로의 시작 번호를 모르면 순서를 맞출 수도, 빠진 것을 찾을 수도 없다. 그래서 데이터보다 번호를 먼저 교환한다.

![3-way 핸드셰이크와 양쪽의 상태](images/handshake-open.svg)

세로 막대가 시간에 따라 바뀌는 양쪽의 상태다. [RFC 9293 3.5절](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.5)의 그림 6을 보고 순서와 상태를 옮겨 그렸고, 번호는 새로 붙였다.

1. 클라이언트가 SYN에 자기 시작 번호 1000을 실어 보낸다.
2. 서버는 "1000을 받았으니 다음은 1001"이라고 확인하면서, 같은 패킷에 자기 시작 번호 5000을 싣는다.
3. 클라이언트가 5000을 확인해 준다. 이 패킷부터 데이터를 실을 수 있다.

SYN은 데이터가 없어도 번호 하나를 차지한다. 그래서 확인 번호가 1001이 된다. 번호를 차지해야 SYN 자체도 확인받고 다시 보낼 수 있다.

### 왜 두 번으로는 안 되나

양쪽이 저마다 "번호를 알린다"와 "확인받는다"를 해야 하니 할 일은 넷이다. 서버의 확인과 서버의 번호를 한 패킷에 합쳐서 셋이 된다.

두 번에서 끝내면 **서버는 자기 번호가 전해졌는지 모른다.** 더 큰 문제는 네트워크를 떠돌다 늦게 도착한 옛 SYN이다.
서버는 SYN만 보고는 지금 것인지 옛것인지 가릴 수 없다. 두 번으로 끝이라면 아무도 원하지 않은 연결을 맺고 자원을 잡아 둔다.
세 번째가 있으면 클라이언트가 엉뚱한 확인 번호를 보고 RST를 보내고, 서버는 그 연결을 지운다.

대가는 **왕복 한 번**이다. 거리가 멀어 왕복에 100ms가 걸리면 첫 요청은 100ms 늦게 떠난다.

### 4-way: 방향마다 따로 닫는다

연결에는 방향이 둘 있다. FIN은 "**내가 보낼 것**이 끝났다"는 뜻이지 "그만 받겠다"는 뜻이 아니다. 그래서 방향마다 FIN과 ACK가 한 쌍씩 필요하다.

![4-way 핸드셰이크와 양쪽의 상태](images/handshake-close.svg)

[RFC 9293 3.6절](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.6)의 그림 12를 보고 순서와 상태를 옮겨 그렸고, 번호는 새로 붙였다. 먼저 닫는 쪽은 클라이언트일 수도, 서버일 수도 있다.

- **②와 ③ 사이가 벌어질 수 있다.** 확인은 운영체제가 바로 보내지만, FIN은 프로그램이 소켓을 닫아야 나간다. 그동안 남은 데이터를 마저 보낼 수 있고, 이때를 반쯤 닫힌 상태라고 한다.
- 보낼 것이 없어 바로 닫으면 ②와 ③이 한 패킷으로 합쳐져 세 번에 끝나기도 한다.
- RST를 보내면 이 절차 없이 바로 끊긴다. 전달 중이던 데이터는 버려질 수 있다.

### TIME_WAIT: 먼저 닫은 쪽이 기다린다

마지막 ACK를 보낸 쪽은 바로 지우지 않고 TIME_WAIT으로 남는다. 이유는 둘이다.

- **마지막 ACK가 사라졌을 때를 대비한다.** 상대는 확인을 못 받으면 FIN을 다시 보낸다. 그때 기억이 남아 있어야 다시 답할 수 있다.
- **옛 패킷이 새 연결에 섞이지 않게 한다.** 같은 IP와 포트 조합으로 곧바로 다시 연결하면, 늦게 온 옛 데이터가 새 연결의 것으로 보일 수 있다.

기다리는 시간은 2MSL이다. MSL은 패킷이 네트워크에서 살아남을 수 있다고 보는 최대 시간이다. 표준은 MSL을 2분으로 잡지만 구현마다 다르고, 리눅스는 TIME_WAIT을 60초로 고정해 두었다.

안전을 얻는 대신 **그동안 그 포트 조합을 내준다.** TIME_WAIT은 고장이 아니라 정상 종료의 흔적이고, 너무 많을 때만 문제가 된다.

### 직접 확인

내 맥의 루프백(자기 자신에게 돌아오는 주소)에서 연결을 맺고, 클라이언트가 먼저 닫으면서 양쪽 상태를 찍는다. `shutdown(SHUT_WR)`은 보내는 방향만 닫는 호출이다.

```bash
python3 -c "
import socket, subprocess
def show(step):
    rows = [l.split() for l in subprocess.run(['netstat', '-an', '-p', 'tcp'], capture_output=True, text=True).stdout.splitlines()]
    find = lambda a, b: next((r[5] for r in rows if len(r) > 5 and r[3] == f'127.0.0.1.{a}' and r[4] == f'127.0.0.1.{b}'), '-')
    print(f'{step:22} client={find(c, s):12} server={find(s, c)}')
srv = socket.socket(); srv.bind(('127.0.0.1', 0)); srv.listen()
cli = socket.create_connection(srv.getsockname())
c, s = cli.getsockname()[1], srv.getsockname()[1]
show('before accept()')
conn, _ = srv.accept()
cli.shutdown(socket.SHUT_WR); show('client sent FIN')
conn.send(b'last words'); print('  client got', cli.recv(100))
conn.close(); show('server sent FIN')
"
```

```
before accept()        client=ESTABLISHED  server=ESTABLISHED
client sent FIN        client=FIN_WAIT_2   server=CLOSE_WAIT
  client got b'last words'
server sent FIN        client=TIME_WAIT    server=-
```

- 서버가 `accept()`를 부르기 전인데 이미 `ESTABLISHED`다. **핸드셰이크는 운영체제가 끝내 놓고, 프로그램은 완성된 연결을 꺼내 갈 뿐이다.**
- 클라이언트가 FIN을 보낸 뒤에도 서버의 데이터를 받았다. 한 방향만 닫힌 것이다. 이때 서버는 `CLOSE_WAIT`에 머문다.
- 서버까지 닫자 서버 쪽은 사라지고, 먼저 닫은 클라이언트만 `TIME_WAIT`으로 남았다.

### 확장: 실무에서는

서버를 만들 때 이 과정은 타임아웃 값과 `netstat`, `ss`에 찍히는 상태로 만난다.

- **연결 타임아웃은 핸드셰이크를 기다리는 시간이다.** 방화벽이 SYN을 조용히 버리면 거절도 오지 않는다. 리눅스 기본값으로는 SYN을 여섯 번 다시 보내고 131초 뒤에야 포기한다. 자바 `HttpClient`라면 `connectTimeout`을 직접 짧게 주고, 응답을 기다리는 시간은 따로 잡는다.
- **`CLOSE_WAIT`이 쌓이면 내 코드부터 본다.** 상대는 닫았는데 내 프로그램이 소켓을 닫지 않았다는 뜻이다. 커널 설정으로 풀 일이 아니라, 응답 본문이나 연결을 닫지 않고 빠져나가는 경로를 찾을 일이다.
- **`TIME_WAIT`이 쌓이면 연결을 다시 쓴다.** 리눅스가 나가는 연결에 쓰는 포트는 기본 28,232개다. 한 목적지로 연결을 매번 새로 맺고 먼저 닫으면 60초씩 묶이니 초당 470개쯤이 한계다. 커넥션 풀이나 Nginx의 업스트림 `keepalive`가 답이고, 핸드셰이크 왕복도 함께 아낀다.
- **로드 밸런서 뒤에서는 서버가 먼저 닫지 않게 한다.** 서버가 FIN을 보낸 순간 ALB가 그 연결로 요청을 보내면 클라이언트는 502를 받는다. AWS는 애플리케이션의 유휴 타임아웃을 ALB보다 길게 잡으라고 권한다.

그래서 상태가 쌓일 때는 커널 값을 만지기 전에 **누가 먼저 닫는지, 연결을 왜 새로 맺는지부터** 보는 편이 맞다고 본다. 새로 맺지 않는 연결은 맺는 비용도 닫는 뒷정리도 없다.

### 참고 자료

- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IP Sysctl - The Linux Kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [include/net/tcp.h - Linux](https://github.com/torvalds/linux/blob/master/include/net/tcp.h)
- [HttpClient.Builder - Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.Builder.html)
- [Module ngx_http_upstream_module - nginx](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [Edit attributes for your Application Load Balancer - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)
- [socket — Low-level networking interface - Python](https://docs.python.org/3/library/socket.html)
