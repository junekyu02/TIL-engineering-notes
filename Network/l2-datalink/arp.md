# ARP

> **ARP는 같은 LAN에서 "이 IP를 쓰는 장비의 MAC은 무엇인가"를 모두에게 묻고, 주인만 답하게 하는 프로토콜이다. 답은 캐시에 잠시 적어 두며, 응답이 진짜인지 확인하지 않는다는 약점을 안고 있다.**

이더넷 프레임을 보내려면 목적지 MAC을 헤더에 적어야 하는데, 사용자와 프로그램이 아는 것은 IP뿐이다.
IP와 MAC의 짝을 장비마다 손으로 적어 둘 수는 있지만, 장비가 바뀌거나 DHCP가 주소를 다시 줄 때마다 모든 표를 고쳐야 한다.
**ARP는 그 짝을 보낼 때가 되어서야 알아낸다.** "같은 대역인데 안 닿는다", "IP가 충돌한다"를 볼 때 먼저 여는 것이 이 캐시다.

### 묻고 답하는 한 번의 교환

PC(192.0.2.10)가 같은 LAN의 프린터(192.0.2.50)에 처음 보내는 상황이다. 주소는 문서용 예시다.

```mermaid
sequenceDiagram
    participant P as PC 192.0.2.10
    participant L as LAN의 다른 장비들
    participant Q as 프린터 192.0.2.50
    P->>L: 캐시에 없다, 요청(브로드캐스트) 192.0.2.50 쓰는 장비 있나?
    P->>Q: (같은 브로드캐스트가 프린터에도 닿는다)
    L-->>L: 내 IP가 아니다, 버린다
    Q->>Q: PC의 IP와 MAC을 캐시에 적는다
    Q->>P: 응답(유니캐스트) 내 MAC은 00:00:5e:00:53:50
    P->>P: 캐시에 적고 대기 중인 패킷을 보낸다
```

ARP 패킷은 IP 패킷이 아니다. 이더넷에 바로 실린다(EtherType `0x0806`). 그래서 **라우터를 넘지 못하고 한 LAN 안에서만 돈다.** IPv4와 이더넷이면 28바이트이고, 칸은 다섯 묶음이다.

| 칸 | 요청일 때 | 응답일 때 |
|---|---|---|
| 하드웨어·프로토콜 종류와 길이 | 이더넷(1), IPv4(`0x0800`), 6, 4 | 같다 |
| opcode | 1 | 2 |
| 보내는 쪽 MAC과 IP | PC의 것 | 프린터의 것 |
| 찾는 쪽 MAC | **비어 있다(모두 0)** | PC의 MAC |
| 찾는 쪽 IP | 192.0.2.50 | PC의 IP |

**요청에 보내는 쪽의 짝이 들어 있다.** 그래서 프린터는 따로 묻지 않고 PC에게 유니캐스트로 답하고, 그 짝을 제 캐시에도 적는다.
목적지가 다른 대역이면 그 서버가 아니라 **게이트웨이의 IP로 ARP를 한다**([MAC 주소와 IP 주소](mac-ip-address.md)에서 다뤘다).

### 캐시는 얼마나 믿는가

매번 브로드캐스트하면 LAN의 모든 장비가 매번 깨어나므로 답을 캐시에 둔다. 다만 상대가 바뀌었을 수 있어 영원히 믿지는 않는다. 리눅스는 이웃 항목마다 상태를 둔다(`ip neigh`로 본다).

| 상태 | 뜻 | 다음으로 |
|---|---|---|
| `INCOMPLETE` | 요청을 보냈고 답을 기다린다 | 답이 오면 `REACHABLE`, 끝내 없으면 `FAILED` |
| `REACHABLE` | 최근에 닿는 것을 확인했다 | 기준 30초의 0.5~1.5배가 지나면 `STALE` |
| `STALE` | 쓸 수는 있지만 의심스럽다 | 다시 보내려 하면 `DELAY` |
| `DELAY` → `PROBE` | 5초 동안 TCP 응답 같은 위 계층의 확인을 기다리고, 없으면 직접 묻는다 | 답이 오면 `REACHABLE` |

**오래된 항목을 바로 지우지 않고 의심만 하다가, 쓸 때 다시 확인한다.** 쓰지 않는 항목은 가비지 컬렉터가 치운다.

### 묻지 않아도 보내는 ARP

- **Gratuitous ARP**: 자기 IP의 짝을 스스로 알린다. 장애 조치로 IP의 주인이 다른 장비로 바뀌었을 때, 주변 캐시를 한 번에 고친다.
- **충돌 감지(RFC 5227)**: 새 IP를 쓰기 전에 보내는 쪽 IP를 0으로 비운 요청을 세 번 보낸다. 누가 답하면 그 주소는 이미 쓰이는 것이다. 문제가 없으면 두 번 알리고 쓴다.
- **Proxy ARP**: 라우터가 다른 대역의 IP를 대신해 제 MAC으로 답한다. 호스트는 대역이 나뉜 줄 모르고 보내도 닿는다. 편하지만 게이트웨이나 마스크 설정이 틀려도 통신이 되어서, 문제를 숨기는 쪽으로 작용한다.

### 확인 없는 응답

RFC 826의 처리 규칙은 **이미 캐시에 있는 IP의 패킷이 오면 opcode를 보기 전에 그 짝을 고쳐 쓴다.** 요청과 응답을 맞춰 보지도 않는다. 그래서 공격자가 "게이트웨이 IP의 MAC은 나다"라는 패킷을 계속 보내면, 피해자의 트래픽이 공격자를 거쳐 간다(ARP 스푸핑). 막는 방법은 둘이다. 바뀌지 않는 장비는 정적 항목으로 고정하거나, 스위치가 DHCP 임대 기록과 대조해 맞지 않는 ARP를 버리게 한다(Dynamic ARP Inspection).

### 직접 확인

파이썬으로 위와 같은 꼴의 요청(게이트웨이 192.0.2.1을 찾는 것)을 바이트로 만들어 본다. 실제로 보내지는 않는다.

```bash
python3 -c "
import struct, socket
pkt = struct.pack('!HHBBH6s4s6s4s', 1, 0x0800, 6, 4, 1, bytes.fromhex('00005e005301'),
    socket.inet_aton('192.0.2.10'), bytes(6), socket.inet_aton('192.0.2.1'))
print(len(pkt), 'bytes'); print(pkt.hex(' '))
"
```

```
28 bytes
00 01 08 00 06 04 00 01 00 00 5e 00 53 01 c0 00 02 0a 00 00 00 00 00 00 c0 00 02 01
```

`00 01`(이더넷), `08 00`(IPv4), `06 04`(길이), `00 01`(요청) 뒤로 보내는 쪽 MAC과 IP, 비어 있는 찾는 쪽 MAC, 찾는 IP(`c0 00 02 01` = 192.0.2.1)가 이어진다.

### 확장: 실무에서는

- **클라우드 로드밸런서 없는 쿠버네티스에서 MetalLB의 L2 모드는 노드 하나가 서비스 IP의 ARP에 답한다.** 그래서 그 서비스로 들어오는 대역폭은 노드 한 대의 대역폭을 넘지 못한다.
- **장애 조치는 클라이언트의 캐시에 달려 있다.** 리더가 바뀌면 Gratuitous ARP를 보내고, 받는 쪽이 캐시를 고쳐야 넘어간다. 문서는 계획된 전환이면 옛 노드를 몇 분 더 살려 두라고 한다.
- **스위치가 먼저 잊으면 패킷이 샌다.** 스위치의 MAC 테이블이 상위 장비의 ARP 캐시보다 빨리 만료되면, 리더가 그대로여도 잠깐씩 끊길 수 있다. `--gratuitous-arp-interval`을 스위치의 에이징 시간보다 짧은 값 가운데 가장 크게 잡는 것이 문서의 권고다.
- **이웃이 많은 노드는 표가 넘친다.** 리눅스는 영구가 아닌 이웃 항목을 `gc_thresh3`(기본 1024)까지만 둔다. 직접 붙은 상대가 많으면 이 값을 늘리라고 커널 문서가 적는다.

그래서 L2로 IP를 옮기는 구조는 **모든 클라이언트의 캐시가 고쳐져야 전환이 끝난다**는 것을 전제로 고르는 편이 맞다고 본다. 전환이 빨라야 하거나 트래픽이 크면 MetalLB의 BGP 모드처럼 라우팅으로 나누는 방식이 낫다.

### 참고 자료

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826.html)
- [RFC 5227: IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227.html)
- [RFC 1027: Using ARP to Implement Transparent Subnet Gateways (Proxy ARP)](https://www.rfc-editor.org/rfc/rfc1027.html)
- [arp(7) - Linux manual page](https://man7.org/linux/man-pages/man7/arp.7.html)
- [ip-neighbour(8) - Linux manual page](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html)
- [IP Sysctl - The Linux Kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [Configuring Dynamic ARP Inspection - Cisco Catalyst 9300](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-12/configuration_guide/sec/b_1712_sec_9300_cg/configuring_dynamic_arp_inspection.html)
- [MetalLB in layer 2 mode - MetalLB](https://metallb.universe.tf/concepts/layer2/)
