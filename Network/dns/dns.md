# DNS와 작동 원리

> **DNS는 도메인 이름을 IP 주소로 바꿔 주는 분산 데이터베이스다. 이름을 점 단위의 계층으로 나누고 계층마다 관리를 아래로 넘겨서, 어느 한 서버도 전체를 알지 못해도 답을 찾는다. 재귀 리졸버가 루트부터 차례로 물어 답을 얻고, TTL 동안 캐시에 둔다.**

서버 IP를 바꿨는데 어떤 사용자는 한참 뒤에도 옛 서버로 들어온다. 서버는 멀쩡한데 호출이 5초씩 멈췄다가 실패한다. 배포한 지 오래된 애플리케이션만 바뀐 주소를 따라가지 못한다.
세 증상 모두 요청이 서버에 닿기 전, **이름을 주소로 바꾸는 단계**에서 생긴다.
이름이 어디서 어떻게 풀리고, 그 결과가 어디에 얼마 동안 남는지를 알아야 원인을 짚을 수 있다.

### DNS: 이름을 IP로 바꾸는 분산 데이터베이스

[패킷은 IP 주소로 길을 찾는다](../l3-network/ip.md). 그런데 사람은 숫자를 외우기 어렵고, 서버를 옮기면 IP가 바뀐다.
그래서 바뀌지 않는 이름을 앞에 두고, 이름에서 주소를 찾는 일을 DNS에 맡긴다. 서버를 옮겨도 이름은 그대로 두고 주소만 고치면 된다.

- **하는 일**: 이름과 값의 짝(레코드)을 보관하고, 물으면 답한다. 이름에 IPv4 주소를 잇는 것이 A 레코드다.
- **보관하는 방식**: 한곳에 모으지 않고 전 세계 서버가 나눠 맡는다.

한곳에 모으지 않는 이유는 규모와 책임이다. 모든 이름을 한 서버가 맡으면 그 서버가 멈출 때 인터넷 전체가 이름을 못 찾고, 도메인 하나를 고칠 때마다 그곳을 거쳐야 한다. 나눠 맡으면 각자 자기 이름만 관리하면 된다.

### 도메인 계층과 위임

도메인 이름은 **오른쪽에서 왼쪽으로** 읽는 계층이다. `www.example.com`은 맨 오른쪽에 생략된 루트(`.`)가 있고, 그 아래로 `com`, `example`, `www`가 이어진다.

| 계층 | 예 | 아는 것 |
|---|---|---|
| 루트 | `.` | `com`, `kr` 같은 최상위 도메인을 누가 맡는가 |
| TLD(최상위 도메인) | `com` | `example.com`을 누가 맡는가 |
| 권한 네임서버 | `example.com` | `www.example.com`의 실제 주소 |

위 계층은 아래 계층의 내용을 모른다. **"그 이름은 저 서버가 맡는다"만 안다.** 이렇게 관리를 아래로 넘기는 것을 위임이라고 하고, 맡은 서버를 가리키는 레코드가 NS다.
루트 서버는 이름으로는 13개지만 실제로는 세계 곳곳에 수백 대가 같은 이름으로 흩어져 있다.

### 조회에 참여하는 넷

- **스텁 리졸버**: 내 컴퓨터의 운영체제에 든 작은 조회 프로그램이다. 직접 돌아다니지 않고 재귀 리졸버 하나에 묻기만 한다.
- **재귀 리졸버**: 대신 돌아다니며 답을 찾아 주는 서버다. 통신사나 공유기, 클라우드가 제공하고, 찾은 답을 캐시한다.
- **루트·TLD 네임서버**: 답 대신 다음에 물을 서버를 알려 준다.
- **권한 네임서버**: 그 도메인의 레코드 원본을 가진 서버다. 여기서 나온 답이 최종 답이다.

### 조회 과정: 루트에서부터 내려간다

![www.example.com을 조회하는 과정](images/dns-resolution.svg)

[브라우저에 주소를 입력하면](../http/browser-request-flow.md) 가장 먼저 일어나는 일이다. 캐시에 아무것도 없을 때의 순서다.

1. **① 질의**: 스텁 리졸버가 재귀 리졸버에 `www.example.com`의 주소를 묻는다.
2. **②③ 루트**: 리졸버가 루트에 묻는다. 루트는 `com`을 맡은 서버 목록을 준다.
3. **④⑤ TLD**: 그 서버에 다시 묻는다. `example.com`을 맡은 서버 목록을 받는다.
4. **⑥⑦ 권한 네임서버**: 거기에 묻고 A 레코드, 곧 실제 주소를 받는다.
5. **⑧ 응답**: 리졸버가 답을 캐시에 넣고 내 컴퓨터에 돌려준다.

질의는 보통 [UDP](../l4-transport/tcp-vs-udp.md) 53번 포트로 오간다. 묻고 답하는 한 번이 전부라 연결을 맺는 왕복이 아깝기 때문이다. 응답이 크면 TCP로 다시 묻는다.

### 재귀 질의와 반복 질의

그림에서 질의의 성격이 둘로 나뉜다.

| | 재귀 질의 (①, ⑧) | 반복 질의 (②~⑦) |
|---|---|---|
| 뜻 | "끝까지 찾아서 답을 달라" | "아는 데까지만 알려 달라" |
| 받는 쪽이 하는 일 | 대신 돌아다닌다 | 다음에 물을 곳을 알려 주고 끝낸다 |
| 누가 누구에게 | 내 컴퓨터가 재귀 리졸버에게 | 재귀 리졸버가 루트, TLD, 권한 네임서버에게 |

이렇게 나눈 이유는 부담을 어디에 둘지에 있다. 루트와 TLD 서버가 대신 돌아다니면 전 세계의 질의마다 상태를 들고 기다려야 해서 버티지 못한다. 그래서 위쪽 서버는 아는 것만 답하고 잊는다.
돌아다니는 수고는 재귀 리졸버가 맡는다. 덕분에 내 컴퓨터는 한 번만 물으면 되고, 리졸버 하나의 캐시를 그 리졸버를 쓰는 모두가 나눠 쓴다.

### TTL과 캐시

매번 루트부터 물으면 느리고 위쪽 서버가 감당하지 못한다. 그래서 레코드마다 **TTL**, 곧 이 답을 캐시에 둬도 되는 시간(초)이 붙어 있다.
캐시는 여러 곳에 있다. 브라우저, 운영체제, 재귀 리졸버가 저마다 갖고, 가까운 곳에 답이 있으면 질의는 더 나가지 않는다.

| | TTL이 길다 | TTL이 짧다 |
|---|---|---|
| 얻는 것 | 질의가 줄고 조회가 빠르다 | 주소를 바꾸면 빨리 퍼진다 |
| 내주는 것 | 바꾼 주소가 늦게 퍼진다 | 질의가 늘고 네임서버에 더 기댄다 |

**DNS에는 "지금 바꿨으니 캐시를 지워라"는 신호가 없다.** 이미 나간 답은 TTL이 끝날 때까지 남는다. 주소를 바꿀 계획이면 미리 TTL을 줄여 두는 이유다. 캐시의 종류와 동작은 "DNS 캐시와 TTL" 글에서 다룬다.

### 직접 확인

`dig +trace`는 재귀 리졸버가 하는 일을 내 컴퓨터에서 직접 해 본다. 단계마다 받은 것과 답한 서버만 남기도록 출력을 추렸다. 내 리졸버의 주소가 찍히는 줄은 `my resolver`로 바꿨다.

```bash
dig +trace +nodnssec www.example.com | awk '$4=="NS"{n++; if(n==1) first=$1" NS "$5} $4=="A"{print "  "$1" A "$5" (TTL "$2")"} /Received/{who=(++step==1)?"my resolver":substr($6,index($6,"(")+1); sub(/\)$/,"",who); if(n) print "  "first" ... "n" servers"; print "^ answered by "who; n=0}'
```

```
  . NS e.root-servers.net. ... 13 servers
^ answered by my resolver
  com. NS d.gtld-servers.net. ... 13 servers
^ answered by i.root-servers.net
  example.com. NS hera.ns.cloudflare.com. ... 2 servers
^ answered by e.gtld-servers.net
  www.example.com. A 104.20.23.154 (TTL 300)
  www.example.com. A 172.66.147.243 (TTL 300)
^ answered by hera.ns.cloudflare.com
```

- 루트는 `com.`의 서버 13개를, `com.` 서버는 `example.com.`의 서버 2개를 알려 줬을 뿐이다. **주소는 마지막 권한 네임서버만 답했다.** 위임이 그대로 보인다.
- 맨 처음 루트 서버 목록은 내 리졸버가 알려 줬다. 루트의 주소는 리졸버가 미리 갖고 시작한다.

같은 이름을 3초 간격으로 두 번 물으면 캐시가 보인다.

```bash
dig +noall +answer www.example.com | head -1; sleep 3; dig +noall +answer www.example.com | head -1
```

```
www.example.com.	111	IN	A	172.66.147.243
www.example.com.	108	IN	A	172.66.147.243
```

둘째 숫자가 TTL이다. 원본은 300인데 그보다 작고, 3초 뒤에는 3이 더 줄었다. 리졸버가 새로 물은 것이 아니라 **캐시에 있던 답을 남은 시간과 함께** 준 것이다.

### 확장: 실무에서는

서버에서 DNS는 다른 서비스를 호출할 때마다 거치는 단계다. 평소에는 캐시 덕에 보이지 않다가, 늦어지거나 옛 답이 남았을 때 드러난다.

- **호출이 꼭 5초씩 멈추면 DNS를 의심한다.** 리눅스의 리졸버는 응답이 없으면 기본 5초를 기다린 뒤 다시 묻는다. 질의가 UDP라 패킷 하나가 사라져도 알 길이 없어서, 상대 서버는 멀쩡한데 내 호출만 5초 늦는다. 기다리는 시간과 횟수는 `/etc/resolv.conf`의 `timeout`, `attempts`로 정한다.
- **자바는 조회 결과를 JVM 안에 따로 캐시한다.** 레코드의 TTL과 상관없이 JVM의 설정을 따르고, 설정에 따라서는 재시작할 때까지 갱신하지 않는다. 로드 밸런서처럼 주소가 바뀌는 대상을 부르는 서버가 오래 떠 있으면 옛 주소로 계속 요청하게 된다. AWS는 `networkaddress.cache.ttl`을 5초로 두라고 권한다.
- **쿠버네티스에서는 이름 하나에 질의가 여러 번 나갈 수 있다.** 파드의 기본 설정은 `ndots:5`라, 점이 다섯 개보다 적은 이름은 클러스터 안의 접미사를 차례로 붙여 먼저 찾아본다. 바깥 도메인을 자주 부르면 헛질의가 쌓인다.
- **클라우드의 리졸버에는 한도가 있다.** AWS VPC가 제공하는 리졸버 같은 링크 로컬 주소의 서비스는 합쳐서 초당 1,024 패킷까지만 받고, 이 한도는 늘릴 수 없다. 요청마다 새로 조회하는 서버는 트래픽이 몰릴 때 여기에 걸려 조회가 실패한다.

그래서 서버에서는 **연결을 다시 써서 조회 횟수를 줄이고, 캐시 시간은 짧게 정해 두는** 편이 맞다고 본다. 조회를 줄이면 지연과 한도 문제가 함께 줄고, 캐시가 짧으면 주소가 바뀌어도 곧 따라간다.

### 참고 자료

- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.html)
- [RFC 9499: DNS Terminology](https://www.rfc-editor.org/rfc/rfc9499.html)
- [RFC 7766: DNS Transport over TCP - Implementation Requirements](https://www.rfc-editor.org/rfc/rfc7766.html)
- [Root Servers - IANA](https://www.iana.org/domains/root/servers)
- [resolv.conf(5) - Linux manual page](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- [Networking Properties - Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/doc-files/net-properties.html)
- [Set the JVM TTL for DNS name lookups - AWS SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/jvm-ttl-dns.html)
- [DNS for Services and Pods - Kubernetes](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [DNS attributes for your VPC - Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html)
