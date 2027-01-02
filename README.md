# TIL — Engineering Notes

> 공부한 기술을 계속 더하고 고쳐 나가는 나의 기술 저장소다.

### 왜 기록하는가

**최고의 하네스는 결국 사람이다.**  
AI가 코드를 짜 주더라도 그 코드를 검증하고 이해하는 것은 내 몫이다.  
이 저장소는 그 검증과 이해를 위한 발판이다.

**"어떻게"보다 "왜"를 먼저 묻는다.**  
어떻게 쓰고 구현했는지보다, 왜 이 기술을 택했는지를 적는다.  
그 기술의 이점과 단점은 무엇인지, 다른 대안은 없었는지.  
이를 두루 이해하는 엔지니어가 되고 싶다.

**넓고 얕게보다, 하나를 깊게.**  
여러 프로젝트를 하며 기술을 얕게 훑고 지나온 적이 많았다.  
이제는 하나를 집중해서 파고들고,  
이해한 것을 온전히 담아 나만의 코드로 구현하려 한다.

**코드는 AI로 만들 수 있지만, 설계는 지식에서 나온다.**  
CS와 기술에 대한 이해가 있으면 더 질 좋은 코드를 설계할 수 있다.  
같은 한 시간을 써도 전혀 다른 구현이 나온다.  
반복되는 작업을 줄이고 효율을 끌어낼 수도 있다.

### 작성 및 정리 내용

이곳은 내가 기술을 공부하고 익히며 담아 두는 곳이다.  
직접 공부한 기술을 정리하고, 그 기술을 보는 견해를 넓히기 위해 쓴다.  
나의 지식 저장소로서, 배운 것을 계속 더하고 고쳐 나간다.

---

#### Retrospective & Thoughts

---

#### Conference & Seminar

---

#### Server

- 웹 서버
  - [웹 서버와 WAS의 차이](Server/web-server/web-server-vs-was.md)
  - [서블릿과 서블릿 컨테이너](Server/web-server/servlet.md)
  - [요청 하나가 서버 안에서 처리되는 전체 흐름](Server/web-server/request-lifecycle.md)
- I/O 모델
  - [요청당 스레드 모델과 이벤트 루프 모델](Server/io/thread-per-request-vs-event-loop.md)

---

#### DevOps

---

#### SRE

---

#### Languages

---

#### Frameworks

- Spring
  - [Spring MVC 구조](Frameworks/spring/mvc/spring-mvc.md)
  - [DispatcherServlet의 개념과 동작 과정](Frameworks/spring/mvc/dispatcher-servlet.md)
  - [서블릿 필터와 인터셉터](Frameworks/spring/mvc/filter-vs-interceptor.md)
  - [@ExceptionHandler로 예외 처리하기](Frameworks/spring/mvc/exception-handler.md)
  - [스프링의 커넥션 풀과 HikariCP 설정](Frameworks/spring/data-access/hikaricp.md)
  - [QueryDSL](Frameworks/spring/data-access/querydsl.md)
  - [@Transactional의 동작 원리](Frameworks/spring/transaction/transactional-internals.md)
  - [트랜잭션 전파 단계](Frameworks/spring/transaction/propagation.md)
  - [격리 수준, readOnly, 롤백 규칙](Frameworks/spring/transaction/isolation-readonly-rollback.md)
- JPA
  - [Hibernate와 Spring Data JPA](Frameworks/jpa/hibernate-spring-data-jpa.md)
  - [영속성 컨텍스트](Frameworks/jpa/persistence-context.md)
  - [변경 감지와 병합](Frameworks/jpa/dirty-checking.md)
  - [연관관계 매핑과 연관관계의 주인](Frameworks/jpa/association-mapping.md)
  - [프록시와 지연 로딩](Frameworks/jpa/proxy-lazy-loading.md)

---

#### Domain Driven Design

---

#### DataBase

- DB 기초
  - [데이터베이스와 DBMS](DataBase/basics/database-dbms.md)
  - [키의 개념과 종류](DataBase/basics/key.md)
  - [정규화](DataBase/basics/normalization.md)
  - [SQL과 NoSQL](DataBase/basics/sql-vs-nosql.md)
- SQL
  - [MySQL 쿼리문 정리](DataBase/sql/mysql-query-summary.md)
  - [SELECT 문의 실행 순서](DataBase/sql/sql-execution-order.md)
  - [조인 연산: INNER JOIN, OUTER JOIN](DataBase/sql/join.md)
- 트랜잭션
  - [트랜잭션과 ACID](DataBase/transaction/transaction-acid.md)
  - [격리 수준과 이상 현상 재현](DataBase/transaction/isolation-level.md)
  - [MVCC](DataBase/transaction/mvcc.md)
  - [비관적 락과 낙관적 락: 원리와 선택 기준](DataBase/transaction/optimistic-pessimistic-lock.md)
  - [데이터베이스 데드락: 발생 조건과 대응](DataBase/transaction/deadlock.md)
- 인덱스
  - [인덱스와 동작 원리](DataBase/index/index.md)
  - [B+Tree](DataBase/index/b-plus-tree.md)
  - [클러스터드 인덱스와 세컨더리 인덱스](DataBase/index/clustered-vs-secondary.md)
  - [복합 인덱스와 컬럼 순서](DataBase/index/composite-index.md)
  - [커버링 인덱스](DataBase/index/covering-index.md)
- 쿼리 튜닝
  - [EXPLAIN으로 실행 계획 읽기](DataBase/query-tuning/explain.md)
  - [슬로우 쿼리를 찾아 고치는 과정](DataBase/query-tuning/slow-query-tuning.md)
- MySQL
  - [MySQL 아키텍처](DataBase/mysql/mysql-architecture.md)
  - [MySQL 8.0 InnoDB 락: 레코드 락, 갭 락, 넥스트 키 락](DataBase/mysql/innodb-locking.md)
- PostgreSQL
  - [MySQL과 PostgreSQL 비교](DataBase/postgresql/mysql-vs-postgresql.md)

---

#### Design Pattern

---

#### Software Engineering

---

#### Network

- 네트워크 기초
  - [네트워크의 기초](Network/basics/network-basics.md)
  - [OSI 7계층과 TCP/IP 4계층](Network/basics/osi-7-tcp-ip-4.md)
- L2 데이터 링크 계층
  - [MAC 주소와 IP 주소: 두 주소가 다 필요한 이유](Network/l2-datalink/mac-ip-address.md)
  - [ARP](Network/l2-datalink/arp.md)
- L3 네트워크 계층
  - [IP(인터넷 프로토콜)](Network/l3-network/ip.md)
  - [서브넷팅과 슈퍼넷팅, CIDR 표기](Network/l3-network/subnetting-supernetting.md)
  - [NAT와 사설 IP](Network/l3-network/nat.md)
- L4 전송 계층
  - [TCP와 UDP](Network/l4-transport/tcp-vs-udp.md)
  - [3-way, 4-way 핸드셰이크](Network/l4-transport/handshake.md)
  - [흐름 제어와 슬라이딩 윈도우](Network/l4-transport/flow-control.md)
  - [혼잡 제어](Network/l4-transport/congestion-control.md)
  - [로드 밸런서: L4와 L7, 분산 알고리즘](Network/l4-transport/load-balancer.md)
- DNS
  - [DNS와 작동 원리](Network/dns/dns.md)
- HTTP
  - [브라우저에 주소를 입력하면 일어나는 일](Network/http/browser-request-flow.md)
  - [HTTP 알아보기](Network/http/http-overview.md)
  - [Stateful과 Stateless](Network/http/stateful-stateless.md)
  - [비연결성](Network/http/connectionless.md)
  - [HTTP 메서드](Network/http/http-methods.md)
  - [메서드의 속성: 안전, 멱등, 캐시 가능](Network/http/method-properties.md)
  - [상태 코드 소개](Network/http/status-codes.md)
  - [인증 헤더와 쿠키](Network/http/cookie-auth-headers.md)
  - [HTTP 캐시 기본 동작: 캐시가 없을 때와 있을 때](Network/http/http-cache.md)
  - [HTTP/1.1, HTTP/2, HTTP/3](Network/http/http-versions.md)
  - [CORS와 동일 출처 정책](Network/http/cors.md)
- TLS
  - [SSL과 TLS](Network/tls/ssl-tls.md)
  - [SSL 핸드셰이크](Network/tls/ssl-handshake.md)
  - [HTTPS가 동작하는 방식](Network/tls/https.md)
- 웹 인프라
  - [프록시와 리버스 프록시](Network/web-infra/proxy-reverse-proxy.md)
  - [CDN](Network/web-infra/cdn.md)
- 실시간 통신
  - [웹소켓과 HTTP의 차이](Network/realtime/websocket.md)
- 네트워크 도구
  - [curl로 요청과 응답 뜯어 보기](Network/tools/curl.md)
  - [패킷 캡처로 핸드셰이크 관찰하기](Network/tools/tcpdump-wireshark.md)

---

#### Security

---

#### Operating System

---

#### Linux

---

#### Computer Architecture

---

#### Data Structure

---

#### Algorithm

---

#### AI

---

#### AI/MLOps

---

#### Mathematics

---

#### Tools

---

#### Certification
