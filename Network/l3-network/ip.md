# IP(인터넷 프로토콜)

> **IP는 서로 다른 네트워크를 건너 목적지 주소까지 패킷을 한 구간씩 넘겨 주는 규칙이다. 주소를 붙이고 다음 구간을 고르는 일만 하고, 도착과 순서는 약속하지 않는다.**

이더넷과 MAC 주소만으로는 한 LAN 안에서만 주고받을 수 있다.
집의 와이파이, 통신사의 광케이블, 데이터센터의 이더넷은 서로 다른 네트워크다. 이것들을 건너려면 **링크 기술과 상관없이 통하는 주소와 포장**이 있어야 한다.
그것이 IP다. TCP, UDP, HTTP가 모두 그 위에서 돈다. **IP가 무엇을 약속하지 않는지** 알아야 TCP가 왜 그렇게 많은 일을 하는지도 보인다.

### IP가 맡은 두 가지 일

- **주소 지정**: 네트워크 인터페이스마다 IP 주소를 붙인다. 앞부분은 네트워크, 뒷부분은 그 안의 호스트다. 장비가 아니라 인터페이스에 붙으므로 랜선과 와이파이를 함께 쓰는 노트북은 주소가 둘이다.
- **전달(포워딩)**: 라우터가 목적지 주소만 보고 다음에 넘길 곳을 고른다. 목적지에 닿을 때까지 이것을 되풀이한다.

```mermaid
flowchart LR
    A[노트북<br/>192.0.2.10] -->|TTL 64| R1[공유기]
    R1 -->|TTL 63| R2[통신사 라우터]
    R2 -->|TTL 62| S[서버<br/>203.0.113.5]
```

**라우터는 전체 경로를 모른다.** 라우팅 테이블에서 "이 목적지는 다음에 누구에게"만 찾는다. 구간마다 프레임의 MAC은 바뀌지만 IP 헤더의 출발지와 목적지는 끝까지 그대로다. 응답도 같은 방식으로 따로 길을 찾아 돌아온다.

### 헤더에서 읽어야 할 칸

IPv4 헤더는 옵션이 없으면 20바이트다. 라우터와 받는 호스트가 실제로 보는 칸은 몇 개 되지 않는다.

| 칸 | 크기 | 하는 일 |
|---|---|---|
| 출발지·목적지 주소 | 각 32비트 | 누가 누구에게. 라우터는 **목적지만** 보고 넘긴다 |
| TTL | 8비트 | 라우터를 하나 지날 때마다 1 준다. 0이 되면 버린다. 경로가 꼬여도 패킷이 영원히 돌지 않는다 |
| Protocol | 8비트 | 안에 실린 것. TCP는 6, UDP는 17, ICMP는 1. 받는 쪽이 이것을 보고 윗층에 넘긴다 |
| Header Checksum | 16비트 | **헤더만** 검사한다. TTL이 바뀌므로 라우터가 구간마다 다시 계산한다 |
| Identification, Flags, Fragment Offset | 32비트 | 링크마다 한 번에 보낼 수 있는 크기(MTU)가 달라서, 큰 패킷을 쪼개고 다시 맞추는 데 쓴다 |

TTL은 이름과 달리 시간이 아니라 **지날 수 있는 라우터 수**로 쓰인다. 리눅스는 보내는 패킷에 64를 넣는다.

### 약속하지 않는 것

IP는 **최선형 전달(best effort)**이다. 보내려고 애쓰지만 결과를 책임지지 않는다. 한계가 실제로 드러나는 모습은 같은 폴더의 "IP 패킷과 패킷 전달, 그 한계" 글에서 따로 다룬다.

| 약속하지 않는 것 | 무슨 일이 생기나 | 누가 메우나 |
|---|---|---|
| 연결 | 받을 쪽이 꺼져 있어도 일단 보낸다 | TCP의 핸드셰이크 |
| 도착 | 라우터가 붐비면 버리고, 버렸다고 다시 보내 주지 않는다 | TCP의 재전송 |
| 순서 | 패킷마다 다른 길로 가서 뒤에 보낸 것이 먼저 올 수 있다 | TCP의 순서 번호 |
| 프로그램 구분 | 호스트까지만 데려다준다 | TCP, UDP의 포트 |

### 일부러 단순하게 만든 이유

**라우터가 연결 상태를 기억하지 않으므로 단순하고 빠르다.** 라우터 한 대가 죽어도 다음 패킷은 다른 길로 가면 된다.
신뢰성 같은 어려운 일은 양 끝의 호스트가 맡는다. 인터넷 설계 원칙(RFC 1958)이 이것을 끝단 원칙(end-to-end)으로 설명한다. 그래서 신뢰성이 필요 없는 프로그램은 UDP로 그 비용을 내지 않고, 필요한 프로그램만 TCP를 쓴다.
대가는 주소다. 주소가 위치에 묶여 있어 네트워크를 옮기면 주소가 바뀌고, IPv4의 32비트(약 43억 개)는 모자라 NAT와 IPv6가 나왔다.

### 직접 확인

파이썬으로 IPv4 헤더 20바이트를 만들고, TTL이 64에서 63으로 줄 때 체크섬이 어떻게 바뀌는지 본다. 네트워크로 보내지는 않는다. 주소는 문서용 예시다.

```bash
python3 -c "
import struct, socket
def csum(h):
    s = sum(struct.unpack('!10H', h))
    while s > 0xffff: s = (s & 0xffff) + (s >> 16)
    return ~s & 0xffff
def header(ttl):
    h = struct.pack('!BBHHHBBH4s4s', 0x45, 0, 40, 1, 0x4000, ttl, 6, 0,
        socket.inet_aton('192.0.2.10'), socket.inet_aton('203.0.113.5'))
    return h[:10] + struct.pack('!H', csum(h)) + h[12:]
for ttl in (64, 63):
    h = header(ttl)
    print('TTL', ttl, h.hex(' '), 'check', csum(h))
"
```

```
TTL 64 45 00 00 28 00 01 40 00 40 06 3c bf c0 00 02 0a cb 00 71 05 check 0
TTL 63 45 00 00 28 00 01 40 00 3f 06 3d bf c0 00 02 0a cb 00 71 05 check 0
```

9번째 바이트(TTL)가 `40`에서 `3f`로 줄자 체크섬 칸이 `3c bf`에서 `3d bf`로 바뀌었다. 체크섬까지 넣어 다시 계산하면 0이 나오는 것이 "헤더가 깨지지 않았다"는 뜻이다. `06`은 Protocol 칸(TCP), `40 00`은 "쪼개지 말라"(DF) 플래그다.

### 확장: 실무에서는

IP 헤더의 칸 가운데 운영에서 가장 자주 말썽이 되는 것은 MTU와 단편화다. "작은 요청은 되는데 큰 응답만 멈춘다"는 증상으로 나타난다.

- **AWS는 구간마다 MTU가 다르다.** 모든 인스턴스가 1500을 지원하고 점보 프레임(9001)도 쓸 수 있다. 하지만 인터넷 게이트웨이, VPN, 리전 사이 구간은 1500까지만 넘긴다.
- **경로 MTU 탐색은 ICMP에 기댄다.** DF가 켜진 큰 패킷을 중간 장비가 버리면 "Fragmentation Needed" ICMP로 알려 준다. AWS 문서는 네트워크 ACL이 ICMP를 막으면 보안 그룹이 허용해도 이 응답을 받지 못한다고 적는다.
- **오버레이 네트워크는 헤더를 하나 더 씌운다.** Calico는 파드의 veth와 터널 장치(IP-in-IP, VXLAN, WireGuard)에 MTU를 두고, 기본으로 노드 설정을 보고 자동으로 정한다. 쪼개지거나 버려지지 않는 가장 큰 값이 성능이 가장 좋다고 문서가 적는다.

그래서 ICMP를 통째로 막는 방화벽 규칙은 피하는 편이 맞다고 본다. 핑을 막는 대가로 경로 MTU 탐색까지 막혀, 큰 응답만 조용히 사라지는 장애가 된다.

### 참고 자료

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.html)
- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [RFC 1958: Architectural Principles of the Internet](https://www.rfc-editor.org/rfc/rfc1958.html)
- [Protocol Numbers - IANA](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml)
- [IP Sysctl - The Linux Kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [Network maximum transmission unit (MTU) for your EC2 instance - Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/network_mtu.html)
- [Configure MTU to maximize network performance - Calico](https://docs.tigera.io/calico/latest/networking/configuring/mtu)
