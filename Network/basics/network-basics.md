# 네트워크의 기초

> **네트워크는 장치들을 이어 데이터를 주고받게 한 것이다. 데이터를 패킷으로 쪼개고, 주소로 상대를 찾고, 프로토콜이라는 약속대로 주고받는다.**

서버는 혼자 일하지 않는다. 요청은 네트워크로 들어오고, DB와 캐시와 다른 서버도 네트워크 너머에 있다.
"연결 거부", "타임아웃", "호스트를 찾을 수 없음" 같은 오류는 코드가 아니라 연결에서 난다.
**이 글은 뒤에 나올 계층, TCP, HTTP를 읽기 위한 낱말 정리다.**

### 네트워크를 이루는 것

네트워크는 **노드**(장치)와 **링크**(장치를 잇는 선이나 전파)로 이루어진다.
노드는 두 종류다. 데이터를 만들고 받는 **호스트**와, 받은 데이터를 다음 곳으로 넘겨주는 **중간 장치**다.

```mermaid
flowchart LR
    A[내 노트북] --- SW[공유기]
    P[휴대폰] --- SW
    SW --- ISP[통신사 망]
    ISP --- R((인터넷))
    R --- S[서버]
```

- 호스트 가운데 요청하는 쪽이 클라이언트, 응답하는 쪽이 서버다. 장치의 종류가 아니라 **역할**이다. 내 서버가 DB에 질의할 때는 내 서버가 클라이언트다.
- 노드끼리 데이터의 형식과 주고받는 순서를 정해 둔 약속이 **프로토콜**이다. 양쪽이 같은 약속을 써야 통신이 된다.

### 범위로 나눈다: LAN과 WAN

- **LAN**은 집, 사무실, 건물 하나처럼 가까운 범위다. 지연이 작고 전송률이 높다.
- **WAN**은 멀리 떨어진 LAN들을 잇는다. 라우터를 여러 번 거쳐 길을 찾아가므로 LAN보다 지연이 크다.

위 그림에서 노트북, 휴대폰, 공유기가 LAN 하나이고, 통신사 망부터가 WAN이다.
**인터넷은 이런 네트워크들을 서로 이은 네트워크의 네트워크다.**

### 보내는 방식: 회선 교환과 패킷 교환

| | 회선 교환 | 패킷 교환 |
|---|---|---|
| 길 | 두 끝 사이에 회선을 먼저 잡고 그 길로만 보낸다 | 잡아 두지 않는다. 조각마다 따로 길을 찾는다 |
| 보내는 단위 | 이어진 비트의 흐름 | 주소가 적힌 헤더를 붙인 조각(패킷) |
| 대가 | 길을 잡아야 보낼 수 있다 | 조각이 사라지거나 순서가 바뀔 수 있다 |

옛 전화망이 회선 교환이고, 인터넷은 패킷 교환이다. 중간 장치가 조각마다 따로 넘기므로 길 하나가 끊겨도 다른 길로 보낼 수 있다.
**패킷 교환의 대가를 메우는 것이 뒤에 나올 TCP의 일이다.** 사라진 조각을 다시 보내고 순서를 맞춘다.

### 주소가 세 가지인 이유

| 주소 | 무엇을 가리키나 | 쓰이는 범위 | 이것을 보고 넘기는 장비 |
|---|---|---|---|
| MAC 주소 | 네트워크 장비(랜카드) 하나. 48비트 | 같은 LAN 안 | 스위치. LAN 안을 잇는다 |
| IP 주소 | 네트워크 위의 호스트 하나 | 네트워크 전체 | 라우터. 네트워크 사이를 잇는다 |
| 포트 번호 | 호스트 안의 프로그램 하나. 0~65535 | 호스트 한 대 안 | 받는 호스트의 운영체제 |

- MAC만 있으면 바로 옆 장치에는 줄 수 있지만 먼 네트워크의 위치를 알 수 없다. 그래서 IP가 있다.
- IP만 있으면 서버까지는 가지만 그 안의 어느 프로그램에 줄지 모른다. 그래서 포트가 있다.
- **IP는 최종 목적지, MAC은 바로 다음 장치를 가리킨다.** 패킷이 라우터를 하나 건널 때마다 MAC은 바뀌고 IP는 그대로다.

### 직접 확인

curl로 실제 연결의 IP와 포트를 찍어 본다. 맥에서 두 번 이어서 돌렸다.

```bash
curl -s -o /dev/null https://example.com -w 'remote     %{remote_ip}:%{remote_port}
local port %{local_port}
'
```

```
remote     172.66.147.243:443
local port 55304
remote     104.20.23.154:443
local port 55305
```

- 서버 쪽 포트는 두 번 다 443이다. 서비스는 **정해진 포트**에서 기다린다. 0~1023이 이런 용도로 나뉘어 있다.
- 내 쪽 포트는 매번 다르다. 운영체제가 연결마다 **임시 포트**를 골라 준다. IANA가 정한 대역은 49152~65535다.

연결 하나는 **(내 IP, 내 포트, 상대 IP, 상대 포트)** 네 값으로 구별된다. 그래서 같은 서버의 443에 연결을 여러 개 열어도 응답이 섞이지 않는다.

### 확장: 실무에서는

- **임시 포트는 바닥날 수 있다.** 네 값 가운데 셋이 같으면 남는 것은 내 포트뿐이다. 서버 한 대가 같은 상대(DB, 외부 API)에 열 수 있는 연결 수는 임시 포트 대역의 크기로 막힌다.
  - 리눅스의 기본 대역은 `net.ipv4.ip_local_port_range`의 32768~60999다. IANA 대역과 다르다.
  - AWS NAT 게이트웨이는 주소 하나로 **같은 목적지에 동시 연결 55,000개**까지 받는다. 문서는 주소를 여덟 개까지 붙여 이 한도를 늘릴 수 있다고 적는다.
  - 그래서 연결을 요청마다 새로 열지 않고 풀에 두고 다시 쓰는 편이 맞다고 본다. 포트도 아끼고 연결을 맺는 왕복도 줄어든다.
- **로드 밸런서는 "무엇을 보고 넘기나"로 갈린다.** AWS의 NLB는 4계층에서, ALB는 7계층에서 동작한다. ALB는 받은 요청을 리스너 규칙에 차례로 맞춰 보고 대상을 고른다. 스위치와 라우터를 가른 것과 같은 기준이다.
- **오류 문구는 세 주소 가운데 어디가 틀렸는지를 가리킨다.** "호스트를 찾을 수 없음"은 이름이 IP로 바뀌지 않은 것이고, "연결 거부"는 IP까지는 갔는데 그 포트에서 기다리는 프로그램이 없는 것이다.

### 참고 자료

- [How does the Internet work? - MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work)
- [What is Computer Networking? - AWS](https://aws.amazon.com/what-is/computer-networking/)
- [A Brief History of the Internet - Internet Society](https://www.internetsociety.org/internet/history-internet/brief-history-internet/)
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122.html)
- [What's the Difference Between LAN and WAN? - AWS](https://aws.amazon.com/compare/the-difference-between-lan-and-wan/)
- [RFC 6335: 포트 번호 대역](https://www.rfc-editor.org/rfc/rfc6335.html)
- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IP Sysctl - The Linux Kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [NAT gateway basics - Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)
- [What is a Network Load Balancer? - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [What is an Application Load Balancer? - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
