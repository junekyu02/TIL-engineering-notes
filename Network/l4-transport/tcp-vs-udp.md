# TCP와 UDP

> **TCP는 연결을 맺고 순서 번호와 확인 응답으로 빠짐없이, 순서대로 전하는 바이트 흐름이다. UDP는 IP에 포트와 체크섬만 붙여 메시지 하나를 그대로 던진다. TCP는 신뢰성을 얻는 대신 왕복과 기다림을 내주고, UDP는 빠르고 단순한 대신 손실을 프로그램에 맡긴다.**

영상 통화가 흔들리면 화면이 잠깐 깨졌다가 그냥 이어진다. 웹 페이지는 멈춰 있다가 한꺼번에 뜬다.
둘 다 패킷을 잃은 것인데 겪는 모습이 다른 것은 **위에서 쓰는 전송 프로토콜이 다르기 때문이다.**
서버가 여는 포트, DNS가 막혔을 때 볼 곳, 로드 밸런서를 고르는 기준이 모두 이 둘의 차이에서 나온다.

### 전송 계층이 메우는 빈칸

[IP](../l3-network/ip.md)는 패킷을 목적지 호스트까지 데려다주지만, 도착과 순서를 약속하지 않고 호스트 안의 어느 프로그램에 줄지도 모른다.
전송 계층(4계층)은 그 위에서 **프로그램과 프로그램을 잇는다.** 대표가 TCP와 UDP다.

둘 다 하는 일은 두 가지다.

- **포트**로 호스트 안의 프로그램을 가린다. 연결 하나가 (내 IP, 내 포트, 상대 IP, 상대 포트) 네 값으로 구별되는 것은 [네트워크의 기초](../basics/network-basics.md)에서 봤다. [NAT](../l3-network/nat.md)가 공인 주소 하나를 나눠 쓸 때 고쳐 쓰는 것도 이 포트다.
- **체크섬**으로 내용이 깨졌는지 본다. 깨진 것은 버린다.

여기까지가 공통이다. 그다음, 잃어버린 것과 뒤바뀐 것을 누가 메우느냐에서 둘이 갈린다.

### UDP: 포트와 체크섬만 붙인다

UDP(User Datagram Protocol)는 IP에 **포트와 체크섬만 더한** 프로토콜이다. 헤더는 8바이트다.

- **연결이 없다.** 보내기 전에 상대가 있는지 묻지 않는다. 첫 패킷에 바로 데이터를 싣는다.
- **보낸 단위가 그대로 도착한다.** 한 번 보낸 것이 데이터그램 하나다. 받는 쪽도 한 번에 하나씩 꺼낸다.
- **잃어버려도, 순서가 바뀌어도 모른다.** RFC 768은 전달과 중복 방지를 보장하지 않는다고 적는다. 필요하면 프로그램이 직접 메운다.

### TCP: 연결을 맺고 번호를 매긴다

TCP(Transmission Control Protocol)는 IP가 약속하지 않은 것을 양 끝의 호스트가 메운다.

- **연결을 맺는다.** 데이터를 보내기 전에 패킷을 주고받아 서로 준비됐는지 확인한다. 이 과정은 다음 글 "3-way, 4-way 핸드셰이크"에서 다룬다.
- **바이트마다 순서 번호를 매긴다.** 받는 쪽은 번호로 순서를 맞추고, 빠진 곳이 있으면 채워질 때까지 뒤의 것을 프로그램에 넘기지 않는다.
- **받은 것을 확인 응답(ACK)으로 알린다.** 확인이 오지 않으면 보낸 쪽이 다시 보낸다.
- **속도를 맞춘다.** 받는 쪽의 버퍼(흐름 제어)와 네트워크의 혼잡(혼잡 제어)을 보고 보내는 양을 줄이고 늘린다. 각각 따로 글이 있다.

그 대가로 **메시지의 경계가 사라진다.** TCP가 넘기는 것은 이어진 바이트의 흐름이다. 세 번 나눠 보낸 것을 한 번에 받을 수 있어서, 메시지를 어디서 끊을지는 프로그램이 정한다(HTTP의 `Content-Length` 같은 것).

![UDP 헤더와 TCP 헤더의 칸 비교](images/tcp-vs-udp-headers.svg)

두 헤더를 32비트 줄로 나란히 놓았다. TCP에만 있는 칸이 위의 일을 하는 자리다. 칸 하나하나는 "TCP 헤더" 글에서 다룬다.
[RFC 768](https://www.rfc-editor.org/rfc/rfc768.html)과 [RFC 9293 3.1절](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.1)의 헤더 그림을 보고 칸과 순서를 그대로 옮겨 그렸다.

### 무엇을 얻고 무엇을 내주나

| | TCP | UDP |
|---|---|---|
| 첫 데이터까지 | 연결을 맺는 왕복이 먼저 | 첫 패킷부터 데이터 |
| 잃어버린 것 | 다시 보낸다 | 모른다. 프로그램 몫 |
| 순서 | 맞춰서 넘긴다 | 도착한 대로 |
| 메시지 경계 | 없다(바이트 흐름) | 보낸 단위 그대로 |
| 헤더 | 20바이트부터 | 8바이트 |
| 양 끝의 상태 | 연결마다 번호와 버퍼를 기억 | 기억하지 않는다 |
| 대표 쓰임 | HTTP/1.1·2, DB 연결, SSH | DNS 조회, 음성·영상, 게임, QUIC |

**TCP가 얻은 신뢰성에는 기다림이 따라온다.** 앞의 패킷 하나가 빠지면 뒤에 이미 도착한 것까지 다시 보낸 것이 올 때까지 묶인다. 이것을 head-of-line 블로킹이라고 한다.
처음의 영상 통화와 웹 페이지가 다르게 보인 이유가 이것이다. 실시간 음성은 늦게 온 정확한 패킷보다 지금의 다음 패킷이 낫다.

그래서 **UDP는 "신뢰성이 필요 없다"보다 "신뢰성을 내 방식대로 만들겠다"는 선택**이기도 하다.
HTTP/3가 쓰는 QUIC은 UDP 위에서 재전송과 혼잡 제어를 다시 만들었다. 스트림마다 순서를 따로 맞추므로 패킷 하나를 잃어도 그 패킷이 실린 스트림만 기다린다(RFC 9000).

### 직접 확인

내 맥의 루프백(`127.0.0.1`, 자기 자신에게 돌아오는 주소)에서 둘을 나란히 돌린다. 포트는 운영체제가 비어 있는 것을 고르게 하고 찍지 않았다.

```bash
python3 -c "
import socket, time
L = '127.0.0.1'
u_rx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); u_rx.bind((L, 0))
u_tx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
for m in (b'one', b'two', b'three'): u_tx.sendto(m, u_rx.getsockname())
print('UDP recv', [u_rx.recv(100) for _ in range(3)])
srv = socket.socket(); srv.bind((L, 0)); srv.listen()
cli = socket.create_connection(srv.getsockname()); conn, _ = srv.accept()
for m in (b'one', b'two', b'three'): cli.send(m)
time.sleep(0.1)
print('TCP recv', [conn.recv(100)])
port = srv.getsockname(); cli.close(); conn.close(); srv.close()
print('UDP to closed port: sent', u_tx.sendto(b'hi', port), 'bytes')
try: socket.create_connection(port)
except OSError as e: print('TCP to closed port:', type(e).__name__)
"
```

```
UDP recv [b'one', b'two', b'three']
TCP recv [b'onetwothree']
UDP to closed port: sent 2 bytes
TCP to closed port: ConnectionRefusedError
```

- 같은 세 번을 보냈는데 **UDP는 세 덩어리로, TCP는 한 덩어리로** 받았다. TCP에는 메시지 경계가 없다.
- 아무도 없는 포트로 UDP는 "보냈다"며 끝났고, TCP는 연결을 맺는 단계에서 거절당했다. UDP는 상대가 있는지 묻지 않는다.

### 확장: 실무에서는

서버 쪽에서 둘의 차이는 포트를 열고, 막고, 나눠 주는 설정에서 드러난다.

- **서버가 여는 포트는 대개 TCP지만, 설정에는 늘 프로토콜이 따로 있다.** 쿠버네티스 Service의 포트는 프로토콜을 적지 않으면 TCP다. UDP로 받는 서버를 올리면 `protocol: UDP`를 직접 적어야 한다.
- **DNS는 UDP만 열어 두면 안 된다.** RFC 7766은 일반 DNS 구현이 UDP와 TCP를 모두 지원해야 한다고 정했다. 응답이 커지면 TCP로 다시 묻기 때문에, 보안 그룹이나 방화벽에서 53번은 두 프로토콜을 다 본다.
- **로드 밸런서도 프로토콜로 갈린다.** AWS ALB의 리스너는 HTTP와 HTTPS뿐이고, UDP를 받으려면 TCP, UDP, QUIC 리스너를 둘 수 있는 NLB를 쓴다. 게임 서버나 DNS처럼 UDP로 받는 서비스는 여기서 길이 정해진다.
- **HTTP/3를 켜면 443이 UDP로도 열려야 한다.** QUIC이 UDP 위에서 돌기 때문이다. RFC 9114는 UDP가 막혀 QUIC 연결이 안 되면 클라이언트가 TCP 위의 HTTP로 다시 시도하라고 정해서, UDP를 막아 두면 오류 없이 HTTP/2 이하로만 이어진다.

그래서 기본은 TCP로 두고, **손실을 감수하는 편이 낫거나 신뢰성을 직접 만들 이유가 있을 때만 UDP를 고르는** 편이 맞다고 본다. UDP를 고르면 재전송, 순서, 혼잡 제어 가운데 필요한 것을 내 코드나 라이브러리가 맡는다는 뜻이다.

### 참고 자료

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768.html)
- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [RFC 7766: DNS Transport over TCP - Implementation Requirements](https://www.rfc-editor.org/rfc/rfc7766.html)
- [socket — Low-level networking interface - Python](https://docs.python.org/3/library/socket.html)
- [Service - Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Listeners for your Network Load Balancers - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html)
- [Listeners for your Application Load Balancers - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html)
