# 흐름 제어와 슬라이딩 윈도우

> **흐름 제어는 받는 쪽의 버퍼가 넘치지 않게 보내는 양을 맞추는 일이다. 받는 쪽이 남은 자리를 윈도우로 알리면, 보내는 쪽은 확인받지 않은 데이터를 그만큼까지만 띄워 둔다. ACK가 올 때마다 이 창이 앞으로 미끄러지고, 받는 프로그램이 읽지 않으면 창이 0이 되어 전송이 멈춘다.**

파일을 보내는 쪽은 빠른데 받는 쪽 프로그램이 디스크에 쓰느라 느리다. 속도를 맞추지 않으면 도착한 데이터를 둘 곳이 없어 버리고, 버린 것을 다시 보내느라 회선만 바빠진다.
반대로 보내는 서버가 이유 없이 멈춘 것처럼 보이는데, 들여다보면 받는 쪽이 읽지 않아서 기다리는 중일 때도 있다.
둘 다 **받는 쪽의 사정이 보내는 쪽에 전해지는 방식**을 알면 풀린다.

### 윈도우: 받을 수 있는 남은 자리

받는 쪽 운영체제는 연결마다 **수신 버퍼**를 둔다. 도착한 데이터를 프로그램이 읽어 갈 때까지 담아 두는 메모리다.
프로그램이 읽는 속도보다 빨리 들어오면 버퍼가 찬다. 넘친 것은 버릴 수밖에 없다.
그래서 받는 쪽은 패킷을 보낼 때마다 TCP 헤더의 윈도우 칸에 **지금 더 받을 수 있는 양**을 적는다.
버퍼 크기에서 도착했지만 프로그램이 아직 읽지 않은 양을 뺀 값이다.

보내는 쪽은 이 값을 넘겨서 보내지 않는다. 이것이 흐름 제어다. 첫 값은 [3-way 핸드셰이크](handshake.md) 때 주고받고, 그 뒤로 ACK마다 새로 알린다.
연결은 양방향이므로 윈도우도 방향마다 하나씩 있다.

### 하나씩 확인받으면 느리다

가장 단순한 방법은 하나 보내고 확인이 오면 다음 것을 보내는 것이다. 넘칠 일은 없지만, 확인을 기다리는 동안 회선이 논다.
왕복에 100ms가 걸리면 1,000바이트씩 1초에 열 번, 10KB가 전부다. 회선이 아무리 빨라도 그렇다.
64,000바이트를 확인 없이 미리 띄워 두면 같은 회선에서 1초에 640KB를 보낸다. 그래서 TCP는 **확인받지 않은 데이터를 윈도우만큼 띄워 둔다.**

### 슬라이딩 윈도우: ACK가 오면 창이 움직인다

보내는 쪽은 순서 번호를 한 줄로 늘어놓고 그 위에 창을 하나 둔다. 창의 왼쪽 끝은 아직 확인받지 못한 첫 바이트, 오른쪽 끝은 거기에 윈도우를 더한 곳이다.

![ACK가 올 때마다 오른쪽으로 움직이는 슬라이딩 윈도우](images/flow-control-window.svg)

한 칸이 1,000바이트다. 네 구역은 [RFC 9293 3.3.1절](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.3.1)의 그림 3을 보고 나눴고, 값과 순서는 새로 붙였다.

1. 처음에는 2,000바이트를 띄워 두었다. 창이 4,000이니 2,000을 더 보낼 수 있다.
2. 그것을 확인받으면 왼쪽 끝이 오른쪽으로 간다. 받는 프로그램이 바로 읽어 윈도우가 그대로 4,000이면 **오른쪽 끝도 같이 가서** 새 자리가 열린다.
3. 프로그램이 읽지 않으면 확인은 오는데 윈도우가 2,000으로 준다. 왼쪽만 가고 **오른쪽 끝은 제자리**다.

3번이 흐름 제어의 핵심이다. ACK는 "도착했다"는 뜻이지 "프로그램이 읽었다"는 뜻이 아니다. 읽은 만큼만 오른쪽 끝이 움직인다.

### 창이 0이 되면

프로그램이 계속 읽지 않으면 왼쪽 끝이 오른쪽 끝에 닿는다. 윈도우 0이고, 보내는 쪽은 멈춘다.

```mermaid
sequenceDiagram
    participant S as 보내는 쪽
    participant R as 받는 쪽
    S->>R: 데이터 2,000바이트
    R-->>S: ACK, 윈도우 0 (버퍼가 찼다)
    Note over S: 새 데이터를 멈춘다
    S->>R: 탐색 (지금은 자리가 있나)
    R-->>S: ACK, 윈도우 0
    Note over R: 프로그램이 버퍼를 읽는다
    R-->>S: 윈도우 4,000
```

자리가 나면 받는 쪽이 새 윈도우를 알린다. 자리가 조금 날 때마다 알리면 잔 조각만 오가므로, 어느 정도 모일 때까지 미룬다.
그런데 이 알림이 사라지면 한쪽은 자리를 기다리고 한쪽은 데이터를 기다리며 영영 멈춘다.
그래서 보내는 쪽이 간격을 늘려 가며 **작은 탐색 패킷**을 보내 윈도우를 다시 묻는다. 답이 오는 한 연결은 끊지 않는다.

### 창의 크기가 속도의 천장이다

왕복 한 번에 윈도우만큼만 보낼 수 있으니 **최대 속도는 `윈도우 ÷ 왕복 시간`**이다. 같은 윈도우라도 멀수록 느리다.

| | 창이 크다 | 창이 작다 |
|---|---|---|
| 얻는 것 | 먼 거리에서도 회선을 채운다 | 연결마다 쓰는 메모리가 적다 |
| 내주는 것 | 연결이 많으면 버퍼 메모리가 커진다 | 확인을 기다리며 회선이 논다 |

윈도우 칸은 16비트라 65,535바이트까지만 적힌다. 이를 늘리는 방법은 "Window Size, MSS, SACK" 글에서 다룬다.
흐름 제어가 지키는 것은 **받는 쪽**이다. 받는 쪽이 넉넉해도 중간 네트워크가 막히면 패킷은 버려진다. 그쪽을 맡는 것이 다음 글의 혼잡 제어이고, 실제로 보내는 양은 둘 중 작은 쪽을 따른다.

### 직접 확인

내 맥의 루프백에서 서버가 읽지 않는 동안 클라이언트가 계속 보낸다. `Recv-Q`는 도착했지만 프로그램이 읽지 않은 양, `Send-Q`는 아직 확인받지 못하고 보내는 쪽에 남아 있는 양이다.

```bash
python3 -c "
import socket, subprocess, time
def show(step):
    time.sleep(0.5)
    rows = [l.split() for l in subprocess.run(['netstat', '-an', '-p', 'tcp'], capture_output=True, text=True).stdout.splitlines()]
    q = lambda a, b, i: next(r[i] for r in rows if len(r) > 5 and r[3] == f'127.0.0.1.{a}' and r[4] == f'127.0.0.1.{b}')
    print(f'{step:33} server Recv-Q={q(s, c, 1):>7}  client Send-Q={q(c, s, 2):>7}')
def repeat(f, limit=10**8):
    n = 0
    try:
        while n < limit: n += f()
    except TimeoutError: return f'{n}, then blocked'
    return f'{n}, no block'
send = lambda: cli.send(b'x' * 1000)
srv = socket.create_server(('127.0.0.1', 0))
cli = socket.create_connection(srv.getsockname()); conn, _ = srv.accept()
c, s = cli.getsockname()[1], srv.getsockname()[1]
cli.settimeout(0.5); conn.settimeout(0.5)
show('client sent ' + repeat(send))
show('server read ' + repeat(lambda: len(conn.recv(65536))))
show('client sent ' + repeat(send, 50000))
"
```

```
client sent 546000, then blocked  server Recv-Q= 401000  client Send-Q= 145000
server read 546000, then blocked  server Recv-Q=      0  client Send-Q=      0
client sent 50000, no block       server Recv-Q=  50000  client Send-Q=      0
```

- 서버가 읽지 않자 서버의 버퍼가 차고, 이어서 보내는 쪽의 버퍼까지 차서 **`send()`가 막혔다.** 받는 쪽이 느린 것이 보내는 프로그램에까지 전해진 것이다.
- 서버가 보낸 만큼 모두 읽고 더 읽을 것이 없어 멈추자 두 값이 0이 됐고, 클라이언트는 다시 보낼 수 있었다. 사라진 데이터는 없다.

### 확장: 실무에서는

서버를 만들 때 흐름 제어는 "느린 쪽이 빠른 쪽을 붙잡는" 모습으로 나타난다.

- **전송이 멈췄으면 `Recv-Q`와 `Send-Q`부터 본다.** 내 서버의 `Recv-Q`가 쌓이면 내 프로그램이 못 읽는 것이고, `Send-Q`가 쌓이면 상대나 네트워크가 못 받는 것이다. 어느 쪽 코드를 볼지가 여기서 갈린다.
- **느린 클라이언트가 내 서버의 스레드를 붙잡지 않게 한다.** 휴대폰이 응답을 천천히 받으면 응답을 쓰는 스레드도 같이 막힌다. Nginx를 앞에 두면 기본값인 `proxy_buffering on`이 응답을 먼저 다 받아 두고 천천히 내보낸다. 실시간으로 흘려보내는 응답이라면 거꾸로 꺼야 한다.
- **DB 결과를 한 줄씩 받아 처리할 때는 처리 속도가 DB에 전해진다.** MySQL에서 결과를 스트리밍하면서 줄마다 오래 걸리는 일을 하면, 창이 닫혀 MySQL이 쓰지 못하고 기다린다. 그 한도가 `net_write_timeout`이고, 넘으면 서버가 쓰기를 포기한다. 느린 처리는 읽기와 떼어 놓거나 나눠서 조회한다.
- **수신 버퍼 크기는 직접 고정하지 않는다.** 리눅스는 연결마다 필요한 만큼 버퍼를 알아서 키운다. 코드에서 `SO_RCVBUF`를 정하면 그 소켓은 자동 조정이 꺼져, 먼 거리의 전송이 오히려 느려질 수 있다.

그래서 흐름 제어에서 막혔을 때는 버퍼를 키우기보다 **읽는 쪽이 왜 느린지를 먼저** 보는 편이 맞다고 본다. 버퍼는 잠깐의 차이를 덮어 줄 뿐, 계속 느린 쪽이 있으면 결국 다시 찬다.

### 참고 자료

- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IP Sysctl - The Linux Kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [netstat(8) - Linux manual page](https://man7.org/linux/man-pages/man8/netstat.8.html)
- [Module ngx_http_proxy_module - nginx](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [JDBC API Implementation Notes - MySQL Connector/J](https://dev.mysql.com/doc/connector-j/en/connector-j-reference-implementation-notes.html)
- [Server System Variables - MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html)
- [socket — Low-level networking interface - Python](https://docs.python.org/3/library/socket.html)
