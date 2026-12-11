# Stateful과 Stateless

> **Stateful은 서버가 앞의 요청을 기억하는 방식이고, Stateless는 요청이 필요한 정보를 다 들고 오는 방식이다. 서버가 기억하지 않으면 어느 서버가 받아도 같은 답을 줄 수 있어서, 서버를 늘리고 바꾸기가 쉬워진다. 그 대신 요청이 커지고, 꼭 필요한 상태를 어디에 둘지 따로 정해야 한다.**

서버를 한 대에서 두 대로 늘렸더니 로그인이 자꾸 풀린다. 새 버전을 배포할 때마다 사용자가 모두 로그아웃된다.
코드는 바뀐 것이 없는데 생기는 일이다. 원인은 서버가 **자기 메모리에 사용자를 기억하고 있었다**는 데 있다.
무엇을 기억하고, 그 기억을 어디에 두는지가 서버를 늘릴 수 있는지를 정한다.

### State: 다음 요청까지 남는 기억

상태는 앞의 요청에서 생겨서 **다음 요청을 처리할 때 필요한 정보**다. 로그인한 사용자가 누구인지, 장바구니에 무엇을 담았는지 같은 것이다.

요청 하나를 처리하는 동안만 쓰고 버리는 지역 변수는 여기서 말하는 상태가 아니다. 다음 요청이 왔을 때도 있어야 하는 것만 문제가 된다.
그래서 질문은 하나로 모인다. **그 정보를 서버가 들고 있을 것인가, 요청이 들고 올 것인가.**

### Stateful: 서버가 기억한다

영화 예매를 세 단계로 나눠 보자. 영화를 고르고, 좌석을 고르고, 결제한다.

- **동작**: 서버가 앞 단계에서 고른 것을 메모리에 적어 둔다. 둘째 요청은 `F7`만, 셋째 요청은 카드 정보만 보내면 된다.
- **장점**: 요청이 작다. 클라이언트는 이번 단계의 일만 말하면 된다.
- **조건**: 세 요청이 **모두 같은 서버로** 가야 한다.

마지막 조건이 문제다. 서버가 두 대가 되면 셋째 요청이 다른 서버로 갈 수 있고, 그 서버는 무엇을 결제하라는 것인지 모른다.

### Stateless: 요청이 다 들고 온다

![같은 예매 세 단계를 Stateful과 Stateless로 처리할 때의 차이](images/stateful-stateless-servers.svg)

왼쪽은 셋째 요청이 서버 2로 가는 순간 깨진다. 오른쪽은 같은 일이 생겨도 그대로 결제된다.

- **동작**: 요청마다 처리에 필요한 것을 모두 싣는다. 셋째 요청은 영화, 좌석, 카드를 함께 보낸다.
- **장점**: 어느 서버가 받아도 된다.
- **조건**: 요청이 커지고, 클라이언트가 보낸 값을 서버가 매번 검증해야 한다. 요청에 적힌 가격을 그대로 믿으면 안 된다.

[HTTP](http-overview.md)는 Stateless로 설계됐다. 요청 하나의 뜻은 그 요청만 보고 알 수 있어야 하고, 같은 연결로 왔다고 해서 같은 사용자가 보낸 것으로 여겨서는 안 된다.
아래에 있는 [TCP는 양 끝이 순서 번호와 연결 상태를 기억하는](../l4-transport/handshake.md) Stateful한 규칙이다. 연결은 상태를 갖지만, 그 위로 오가는 요청끼리는 서로를 모른다.

### Scale-out과 장애: 무엇을 얻고 무엇을 내주나

Scale-out은 서버 한 대를 키우는 대신 같은 서버를 여러 대로 늘리는 것이다. 늘린 서버가 바로 일하려면 **기존 서버와 똑같은 답을 낼 수 있어야** 한다. 서버마다 기억이 다르면 이것이 되지 않는다.

| | Stateful | Stateless |
|---|---|---|
| 요청이 갈 서버 | 기억을 가진 서버로 정해져 있다 | 아무 서버나 된다 |
| 서버를 늘리면 | 새 서버는 기존 사용자를 받지 못한다 | 바로 나눠 받는다 |
| 서버가 죽으면 | 그 서버의 기억이 사라지고, 사용자는 처음부터 다시 한다 | 같은 요청을 다른 서버로 보내면 된다 |
| 요청의 크기 | 작다 | 크다. 같은 정보를 매번 보낸다 |
| 맞는 곳 | 실시간 게임, 채팅 연결, DB처럼 상태가 곧 일인 곳 | 웹 API 서버 |

DB나 채팅 서버는 기억하는 것이 곧 하는 일이라 Stateless로 만들 수 없다. **상태를 없애는 것이 아니라, 자주 늘리고 바꾸는 서버에서 덜어 내는 것**이 목표다.

### 상태를 두는 곳: 메모리, 외부 저장소, 토큰

HTTP가 기억하지 않는데도 로그인은 유지된다. 브라우저가 요청마다 **쿠키**를 함께 보내기 때문이다.
보통은 로그인 때 서버가 세션 번호를 만들어 쿠키로 주고, 다음 요청에 실려 온 번호로 사용자를 찾는다. 이때 번호에 딸린 정보를 어디에 두는지에 길이 갈린다.

| 두는 곳 | 얻는 것 | 내주는 것 |
|---|---|---|
| 서버 메모리 | 가장 단순하고 빠르다 | 서버가 늘거나 재시작하면 깨진다 |
| 서버 메모리 + 스티키 세션(같은 사용자를 늘 같은 서버로 보내기) | 코드를 고치지 않고 여러 대로 간다 | 그 서버가 죽으면 세션도 사라지고, 부하가 쏠린다 |
| 서버끼리 세션 복제 | 한 대가 죽어도 남는다 | 대수가 늘수록 복제하는 양이 는다. 톰캣 문서는 전체 복제를 4대쯤까지만 권한다 |
| 외부 저장소(Redis, DB) | 서버는 Stateless가 되고, 로그아웃도 바로 된다 | 요청마다 저장소를 거치고, 저장소가 멈추면 로그인도 멈춘다 |
| 토큰(서명한 정보를 클라이언트가 보관) | 저장소 없이 서명만 확인하면 된다 | 만료 전에 무효로 만들기 어렵다 |

마지막 줄의 한계는 얻은 것의 뒷면이다. 서버가 아무것도 기억하지 않으니 "이 토큰은 이제 안 된다"는 사실도 기억하지 못한다. 막으려면 차단 목록을 두어야 하는데, 그러면 다시 상태가 생긴다.

### 직접 확인

같은 서버를 포트만 바꿔 두 개 띄우고, 한쪽에서 로그인한 뒤 다른 쪽에 물어본다. `session`은 서버 메모리에 적는 방식이고, `token`은 이름에 서명을 붙여 돌려주는 방식이다.

```python
# app.py
import sys, hmac, hashlib, http.server
KEY = b'example-key'          # 모든 서버가 같은 키를 갖는다
sessions = {}                 # 이 서버의 메모리에만 있다
sign = lambda user: hmac.new(KEY, user.encode(), hashlib.sha256).hexdigest()

class App(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        path, _, value = self.path.partition('?')
        if path == '/session-login':
            body = f's{len(sessions) + 1}'; sessions[body] = value
        elif path == '/session-me':
            body = sessions.get(value, '401 who are you?')
        elif path == '/token-login':
            body = f'{value}.{sign(value)}'
        else:
            user, _, mac = value.partition('.')
            body = user if hmac.compare_digest(mac, sign(user)) else '401 bad token'
        self.send_response(401 if body.startswith('401') else 200); self.end_headers()
        self.wfile.write(body.encode())
    def log_message(self, *args): pass

http.server.HTTPServer(('127.0.0.1', int(sys.argv[1])), App).serve_forever()
```

```bash
python3 app.py 9001 & A=$!; python3 app.py 9002 & B=$!; sleep 1
ask() { echo "$1 $2: $(curl -s "127.0.0.1:$2/$1-me?$3")"; }
SID=$(curl -s '127.0.0.1:9001/session-login?mina'); TOKEN=$(curl -s '127.0.0.1:9001/token-login?mina')
ask session 9001 $SID; ask session 9002 $SID; ask token 9001 $TOKEN; ask token 9002 $TOKEN
kill $A; python3 app.py 9001 & A=$!; sleep 1; echo "-- 9001 restarted"
ask session 9001 $SID; ask token 9001 $TOKEN
kill $A $B
```

```
session 9001: mina
session 9002: 401 who are you?
token 9001: mina
token 9002: mina
-- 9001 restarted
session 9001: 401 who are you?
token 9001: mina
```

- 9001에서 로그인한 세션을 9002는 모른다. **서버를 두 대로 늘렸을 때 로그인이 풀리는 것이 이 장면이다.** 재시작하면 로그인을 받아 준 9001조차 잊는다.
- 토큰은 두 서버 모두, 재시작한 뒤에도 통했다. 서버가 기억한 것이 없고 같은 키로 서명만 확인했기 때문이다.

출력이 보기 쉽도록 세션 번호를 `s1`처럼 매겼다. 실제 세션 번호는 추측할 수 없는 난수여야 한다.

### 확장: 실무에서는

컨트롤러는 요청마다 새로 불리니 Stateless로 보이지만, 상태는 생각보다 여러 자리에 숨어 있다.

- **로그인이 배포 때마다 풀리면 세션이 톰캣의 메모리에 있는지 본다.** `HttpSession`에 담은 값은 기본으로 그 서버의 메모리에 있고, 스프링 부트는 재시작할 때 세션을 저장하지 않는 것이 기본값이다. Spring Session에 Redis를 붙이면 `HttpSession`을 쓰는 코드는 그대로 두고 저장하는 자리만 밖으로 옮길 수 있다. 이제 Redis가 멈추면 로그인도 멈추므로, Redis의 이중화까지 함께 봐야 한다.
- **세션을 옮겨도 자바 객체의 필드가 남는다.** 스프링의 빈은 기본이 싱글톤이라, 서비스 클래스의 필드에 둔 `Map`은 그 서버만의 기억이 된다. 인증 번호를 여기에 넣으면 발급한 서버와 확인하는 서버가 다를 때 틀렸다고 나온다. 업로드한 파일을 로컬 디스크에 두는 것도 같다. 다음 요청에 필요한 것은 DB, Redis, 객체 저장소로 보낸다.
- **스티키 세션은 급할 때의 다리로 쓴다.** ALB에서 켜면 처음 한 번만 부하 분산 알고리즘이 서버를 고르고, 그 뒤로는 쿠키를 보고 같은 서버로 보낸다. 부하가 몰려 서버를 늘려도 기존 사용자는 옮겨 오지 않아서, 바쁜 서버는 계속 바쁘다.
- **방화벽 규칙에서도 같은 말을 만난다.** AWS의 보안 그룹은 Stateful이라 들어온 요청의 응답은 저절로 나간다. 네트워크 ACL은 Stateless라 나가는 응답도 따로 허용해야 한다. ACL에 들어오는 443만 열고 응답이 나갈 포트를 빠뜨리면, 서버는 답했는데 클라이언트는 타임아웃을 본다.

그래서 웹 서버는 **언제 꺼져도 되는 것으로 보고 짜되, 로그인 세션은 외부 저장소에서 시작하는** 편이 맞다고 본다. 토큰은 저장소를 거치지 않아 가볍지만, 바로 로그아웃시켜야 하는 서비스라면 차단 목록이라는 상태를 다시 들이게 된다.

### 참고 자료

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265.html)
- [Processes - The Twelve-Factor App](https://12factor.net/processes)
- [Clustering/Session Replication How-To - Apache Tomcat 10.1](https://tomcat.apache.org/tomcat-10.1-doc/cluster-howto.html)
- [Spring Session](https://docs.spring.io/spring-session/reference/index.html)
- [Spring Session - Spring Boot](https://docs.spring.io/spring-boot/reference/web/spring-session.html)
- [Common Application Properties - Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/appendix/application-properties/index.html)
- [Bean Scopes - Spring Framework](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
- [JSON Web Token Cheat Sheet - OWASP](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html)
- [Edit target group attributes for your Application Load Balancer - AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [Network ACL basics - Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/nacl-basics.html)
