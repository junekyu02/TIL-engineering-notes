# 혼잡 제어

> **혼잡 제어는 네트워크가 막히지 않게 보내는 쪽이 스스로 양을 조절하는 일이다. 네트워크는 여유가 얼마인지 알려 주지 않으므로, 조금씩 늘려 보다가 패킷을 잃으면 크게 줄이면서 짐작한다. 그래서 새 연결은 늘 느리게 시작하고, 손실 한 번에 속도가 크게 떨어진다.**

서버도 클라이언트도 한가한데 전송이 느리다. 같은 파일을 두 번째 받을 때가 첫 번째보다 빠르다. 패킷을 1%쯤 잃었을 뿐인데 속도는 1%보다 훨씬 많이 떨어진다.
모두 TCP가 **네트워크의 여유를 짐작하며 속도를 정하기 때문에** 생기는 일이다.
이 조절이 없으면 느려지는 데서 그치지 않고 네트워크 전체가 쓸모없어질 수 있다.

### Congestion Collapse: 모두가 마음껏 보내면 무너진다

라우터는 들어온 패킷을 줄 세웠다가 내보낸다. 나가는 속도보다 많이 들어오면 줄이 차고, 그 뒤에 온 패킷은 버린다.

여기서 보내는 쪽이 잃은 만큼 바로 다시 보내면 줄은 더 길어지고 더 많이 버려진다. 회선은 꽉 찼는데 실려 가는 것은 대부분 다시 보낸 패킷이라, **쓸모 있는 데이터는 거의 도착하지 않는다.**
이것이 혼잡 붕괴다. 1980년대 중반에 인터넷에서 실제로 관찰됐고, 그 뒤 TCP에 혼잡 제어가 들어갔다.

### cwnd: 보내는 쪽이 짐작한 한도

[흐름 제어](flow-control.md)에서는 받는 쪽이 남은 자리를 윈도우(rwnd)로 알려 준다. 네트워크는 그런 숫자를 주지 않는다.
그래서 보내는 쪽이 "지금 이만큼은 네트워크에 띄워도 되겠다"는 값을 직접 정해 둔다. 이것이 **혼잡 윈도우(cwnd)**다.

| | 흐름 제어 (rwnd) | 혼잡 제어 (cwnd) |
|---|---|---|
| 지키는 것 | 받는 쪽의 버퍼 | 중간의 네트워크 |
| 값을 정하는 쪽 | 받는 쪽이 알려 준다 | 보내는 쪽이 짐작한다 |
| 값이 있는 곳 | TCP 헤더의 윈도우 칸 | 보내는 쪽 운영체제의 기억 |

- **실제 한도**: 확인받지 않고 띄워 두는 양은 `min(rwnd, cwnd)`를 넘지 못한다.
- **단위**: 보통 MSS(패킷 하나에 싣는 최대 데이터)의 개수로 센다.
- **범위**: 연결마다 따로 있다. 한 연결에서 키운 값은 다른 연결에 쓰이지 않는다.

### Slow Start와 Congestion Avoidance

연결을 막 맺은 때에는 여유가 얼마인지 전혀 모른다. 그래서 빨리 찾는 단계와 조심하는 단계로 나눠 늘린다. 둘을 가르는 기준선이 ssthresh다.

**Slow Start (느린 시작)**
- **원리**: 여유를 모르니 작게 시작하되, 한계 근처까지는 빨리 간다.
- **동작**: 왕복마다 cwnd를 두 배로 늘린다. 리눅스는 패킷 10개에서 시작한다.
- **끝나는 조건**: cwnd가 ssthresh에 닿거나 패킷을 잃었을 때.

**Congestion Avoidance (혼잡 회피)**
- **원리**: 한계가 가까울 수 있으니 조금씩 떠본다.
- **동작**: 왕복마다 cwnd를 하나씩만 늘린다.
- **끝나는 조건**: 패킷을 잃었을 때.

"느린 시작"은 처음 값이 작아서 붙은 이름이고, 늘어나는 속도는 가장 빠르다. ssthresh는 처음에는 아주 높게 두고, 패킷을 잃으면 그때 띄워 둔 양의 절반으로 잡는다. 지난번에 탈이 난 지점의 절반까지는 안전했다고 보는 것이다.

![왕복마다 바뀌는 혼잡 윈도우](images/congestion-control-cwnd.svg)

네트워크가 왕복마다 32개까지 감당한다고 두고, 아래의 규칙대로 계산한 예시다. 톱니처럼 천천히 올랐다가 뚝 떨어지는 모양이 되풀이된다.

### Fast Retransmit과 Fast Recovery, 그리고 타임아웃

TCP는 패킷을 잃으면 네트워크가 막혔다고 본다. 잃은 것을 아는 길이 둘이고, 그에 따라 줄이는 폭이 다르다.

| 신호 | 무슨 뜻인가 | 대응 |
|---|---|---|
| 같은 ACK가 세 번 더 온다 | 하나가 빠졌지만 뒤의 것은 도착하고 있다 | 바로 다시 보내고, cwnd를 절반으로 |
| 타임아웃 | 아무 확인도 오지 않는다 | cwnd를 1로, 느린 시작부터 다시 |

- **Fast Retransmit (빠른 재전송)**: 받는 쪽은 순서가 어긋난 패킷을 받을 때마다 "나는 아직 이 번호를 기다린다"는 같은 ACK를 보낸다. 세 번째 중복 ACK에서 타임아웃을 기다리지 않고 다시 보낸다.
- **Fast Recovery (빠른 회복)**: 다시 보낸 뒤 1로 돌아가지 않고, 절반에서 혼잡 회피로 이어 간다.

세 번을 기다리는 것은 한두 번은 순서만 바뀐 것일 수 있어서다. 두 신호를 다르게 대하는 이유는 증거의 차이에 있다. **중복 ACK가 온다는 것은 뒤의 패킷이 도착하고 있다는 뜻이고, 길이 아직 뚫려 있다는 증거다.** 타임아웃은 그 증거조차 없는 때라 처음부터 다시 짐작한다.

### AIMD: 더하기로 늘리고 곱하기로 줄인다

혼잡 회피의 "하나씩 늘리고, 잃으면 절반"을 AIMD라고 부른다. 늘릴 때는 더하고 줄일 때는 곱한다는 뜻이다.

이 비대칭 덕분에 **서로를 모르는 연결들이 회선을 고르게 나눠 쓴다.** 한 회선을 36과 2로 나눠 쓰던 두 연결이 함께 손실을 겪으면 18과 1이 된다. 많이 쓰던 쪽이 훨씬 많이 내놓는다. 그 뒤로는 둘 다 똑같이 하나씩 늘린다. 이것이 되풀이되면 차이가 점점 줄어든다.
거꾸로 늘릴 때 곱하고 줄일 때 똑같이 빼면 많이 쓰던 쪽이 계속 앞선다.

### Reno, CUBIC, BBR: 무엇을 신호로 볼까

"잃으면 절반"은 가장 기본이 되는 방식이고 Reno라고 부른다. 무엇을 보고 얼마나 움직이느냐에 따라 방식이 갈린다.

| 방식 | 신호 | 얻는 것 | 내주는 것 |
|---|---|---|---|
| Reno | 손실 | 단순하다 | 빠르고 먼 회선에서는 하나씩 늘려 다 채우는 데 오래 걸린다 |
| CUBIC | 손실 | 덜 줄이고(30%) 지난 한계 근처까지 빨리 돌아온다. 리눅스, 윈도우, 애플의 기본값 | 여전히 잃을 때까지 밀어 넣어 라우터의 줄이 길어진다 |
| BBR | 측정한 전송 속도와 왕복 시간 | 혼잡과 상관없는 손실에 덜 흔들리고 줄을 짧게 유지한다 | 측정한 모델에 기대어 복잡하고, 표준은 아직 초안이다 |

라우터가 패킷을 버리기 전에 막힌다고 표시해 주는 방법(ECN)도 있다. 이것은 "TCP 플래그와 ECN" 글에서 본다.
각각의 계산은 "손실 기반 혼잡 제어: Reno와 CUBIC", "차세대 혼잡 제어: BBR과 QUIC" 글에서 다룬다.

### 직접 확인

맥은 연결의 상태를 소켓 옵션 `TCP_CONNECTION_INFO`로 읽게 해 준다. 루프백에서 데이터를 보내며 운영체제가 실제로 들고 있는 cwnd를 찍는다. 값은 바이트라서 MSS로 나눠 패킷 수로도 적었다.

```bash
python3 -c "
import socket, struct, threading, time
def show(sock, label):
    mss, ssthresh, cwnd = struct.unpack_from('III', sock.getsockopt(socket.IPPROTO_TCP, 0x106, 64), 16)
    print(f'{label:22} cwnd={cwnd:>7} bytes = {cwnd / mss:4.1f} x mss({mss})  ssthresh={ssthresh}')
srv = socket.create_server(('127.0.0.1', 0))
def drain(conn):
    while conn.recv(1 << 20): pass
def connect():
    cli = socket.create_connection(srv.getsockname())
    threading.Thread(target=drain, args=(srv.accept()[0],), daemon=True).start()
    return cli
a = connect(); show(a, 'A: just connected')
sent = 0
for total in (20000, 100000, 400000):
    a.sendall(b'x' * (total - sent)); sent = total; time.sleep(0.2)
    show(a, f'A: sent {sent} bytes')
show(connect(), 'B: just connected')
"
```

```
A: just connected      cwnd= 163320 bytes = 10.0 x mss(16332)  ssthresh=1073725440
A: sent 20000 bytes    cwnd= 183320 bytes = 11.2 x mss(16332)  ssthresh=1073725440
A: sent 100000 bytes   cwnd= 263320 bytes = 16.1 x mss(16332)  ssthresh=1073725440
A: sent 400000 bytes   cwnd= 541328 bytes = 33.1 x mss(16332)  ssthresh=1073725440
B: just connected      cwnd= 163320 bytes = 10.0 x mss(16332)  ssthresh=1073725440
```

- 새 연결의 cwnd는 **정확히 MSS의 10배**에서 시작한다. ssthresh는 아주 큰 값이라 지금은 느린 시작 단계다.
- 2만 바이트가 확인되자 cwnd가 2만, 10만 바이트가 확인되자 처음보다 10만 늘었다. **확인받은 만큼 더 띄울 수 있게 되는 것**이고, 이것이 왕복마다 두 배가 되는 까닭이다.
- A가 키워 놓은 뒤에 맺은 B는 다시 10배에서 시작한다. cwnd는 연결마다 따로다.

루프백에서는 패킷을 잃지 않아서 절반으로 줄어드는 모습은 볼 수 없었다.

### 확장: 실무에서는

혼잡 제어는 운영체제가 알아서 하지만, 연결을 어떻게 쓰느냐는 서버 코드와 설정이 정한다.

- **첫 응답이 유난히 느리면 왕복 횟수를 센다.** 새 연결은 패킷 10개, 14KB쯤에서 시작해 왕복마다 두 배가 된다. 그래서 100KB 응답은 세 번, 1MB는 손실이 없어도 일곱 번의 왕복이 든다. 왕복 200ms인 해외 사용자에게는 1초가 넘는다. 회선을 늘려도 이 횟수는 줄지 않으니, 응답을 압축하거나 가까운 CDN에서 줘서 왕복 시간과 크기를 줄인다.
- **연결을 다시 쓰면 키워 둔 cwnd도 다시 쓴다.** 요청마다 연결을 새로 맺으면 매번 10개에서 다시 시작한다. HTTP 클라이언트와 DB의 커넥션 풀이 아끼는 것은 [핸드셰이크](handshake.md) 왕복만이 아니다. 다만 리눅스는 기본으로 잠시 쉰 연결의 cwnd를 도로 줄이고, 이것을 끄는 커널 설정이 `tcp_slow_start_after_idle`이다.
- **전송이 느리면 리눅스에서 `ss -ti`로 연결을 본다.** 연결마다 `cwnd`와 `ssthresh`, 재전송이 나온다. `cwnd`가 작고 재전송이 늘고 있으면 경로에서 패킷을 잃는 것이고, `cwnd`가 넉넉한데 느리면 받는 쪽이나 내 프로그램을 본다.
- **재시도에도 같은 생각을 쓴다.** 힘든 서버에 모든 클라이언트가 곧바로 다시 요청하면, 잃은 만큼 바로 다시 보내던 혼잡 붕괴와 같은 일이 애플리케이션에서 벌어진다. AWS는 재시도 간격을 점점 늘리고 무작위 시간을 섞어 요청이 한꺼번에 몰리지 않게 하라고 설명한다.

그래서 알고리즘을 바꾸기 전에 **연결을 오래 쓰고, 보낼 것을 줄이는 일**을 먼저 하는 편이 맞다고 본다. CUBIC을 BBR로 바꾸는 것은 손실이 잦은 먼 경로처럼 이유가 측정으로 보일 때의 선택이다.

### 참고 자료

- [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681.html)
- [RFC 2914: Congestion Control Principles](https://www.rfc-editor.org/rfc/rfc2914.html)
- [RFC 6928: Increasing TCP's Initial Window](https://www.rfc-editor.org/rfc/rfc6928.html)
- [RFC 9438: CUBIC for Fast and Long-Distance Networks](https://www.rfc-editor.org/rfc/rfc9438.html)
- [BBR Congestion Control (Internet-Draft)](https://datatracker.ietf.org/doc/draft-ietf-ccwg-bbr/)
- [IP Sysctl - The Linux Kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [include/net/tcp.h - Linux](https://github.com/torvalds/linux/blob/master/include/net/tcp.h)
- [netinet/tcp.h (tcp_connection_info) - Apple XNU](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/netinet/tcp.h)
- [ss(8) - Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html)
- [Timeouts, retries, and backoff with jitter - AWS Builder Center](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter)
