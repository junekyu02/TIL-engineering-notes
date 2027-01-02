# 격리 수준, readOnly, 롤백 규칙

`@Transactional`의 괄호 안에는 트랜잭션의 성질을 바꾸는 속성을 적을 수 있다.
그중 `isolation`은 남의 변경을 어디까지 볼지, `readOnly`는 읽기만 할 것인지, `rollbackFor`는 어떤 예외에 되돌릴지를 정한다.
세 속성이 트랜잭션의 어느 시점에 무엇을 바꾸는지, 적지 않았을 때의 기본값은 무엇인지를 정리한다.

### 세 속성이 걸리는 시점: 시작, 실행, 끝

![트랜잭션이 시작될 때 isolation과 readOnly가 커넥션과 Hibernate를 준비하고, 끝날 때 롤백 규칙이 커밋 여부를 정하는 흐름](images/isolation-readonly-rollback-timing.svg)

| 속성 | 기본값 | 일하는 시점 |
|---|---|---|
| `isolation` | `DEFAULT` (DB의 설정을 따름) | 시작할 때 |
| `readOnly` | `false` | 시작할 때 준비하고 실행 내내 |
| `rollbackFor`, `noRollbackFor` | 없음 (런타임 예외와 `Error`만 롤백) | 예외가 메서드 밖으로 나올 때 |

앞의 두 속성은 **트랜잭션을 새로 시작할 때만** 의미가 있다. 이미 열린 트랜잭션에 [참여하는 메서드](propagation.md)라면, 안쪽에 적은 격리 수준과 `readOnly`는 오류 없이 무시된다.

### isolation: 커넥션의 격리 수준을 잠시 바꾼다

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public LoanReport monthlyReport(YearMonth month) { ... }
```

격리 수준을 실제로 구현하는 것은 DB다. Spring은 커넥션에 설정을 전할 뿐이다.

1. 빌린 커넥션의 지금 격리 수준을 확인
2. 지정한 값과 다르면 바꾸고, 원래 값을 기억
3. 트랜잭션이 끝나면 원래 값으로 되돌려 풀에 반납

되돌리는 단계가 있어서, 같은 커넥션을 다음에 빌린 요청은 영향을 받지 않는다.
값마다 어떤 현상을 막는지는 DBMS에 따라 다르므로 [격리 수준과 이상 현상](../../../DataBase/transaction/isolation-level.md)에서 따로 다뤘다.

### readOnly: 드라이버와 Hibernate에 전하는 힌트

`readOnly = true`는 "쓰기 금지"라는 명령보다 "읽기만 할 것이니 아낄 수 있는 일은 아껴라"라는 힌트에 가깝다. 힌트를 받은 쪽이 각자 할 일을 정한다.

| 받는 쪽 | 하는 일 | 얻는 것 |
|---|---|---|
| Hibernate | 플러시 모드를 `MANUAL`로 바꿈 | 커밋할 때 바뀐 엔티티를 찾지 않음 |
| Hibernate | 조회한 엔티티의 스냅샷을 만들지 않음 | 엔티티를 많이 읽을 때 메모리를 아낌 |
| MySQL 드라이버 | 세션을 `READ ONLY`로 바꾸는 명령을 보냄 | InnoDB가 트랜잭션 ID를 만들지 않음 |

플러시는 메모리에서 바뀐 엔티티를 SQL로 DB에 보내는 일이고, 스냅샷은 무엇이 바뀌었는지 비교하려고 떠 두는 처음 상태다. 수정하지 않는다면 둘 다 필요가 없다.

- 내주는 것도 있음. MySQL 드라이버는 읽기 전용으로 바꾸고 되돌리는 명령을 보내느라 DB를 더 오감
- 스냅샷 생략은 트랜잭션이 영속성 컨텍스트(JPA가 엔티티를 보관하는 곳)를 새로 열 때만 적용됨. `spring.jpa.open-in-view`가 켜진 웹 요청은 먼저 열린 것을 이어 쓰므로 플러시만 꺼짐

### readOnly에서 데이터를 고치면: 오류가 날 수도, 조용히 사라질 수도 있다

힌트라서 결과가 한 가지가 아니다. MySQL과 Hibernate를 쓴다면 이렇게 갈린다.

| 한 일 | 결과 |
|---|---|
| `loan.extend()`처럼 엔티티의 값만 바꿈 | 플러시가 없어 **오류 없이 저장되지 않음** |
| `JdbcTemplate`으로 `UPDATE` | 드라이버가 읽기 전용 커넥션이라며 예외 |
| JPQL로 `UPDATE` | 위와 같음 |

가장 까다로운 것이 첫 줄이다. 메서드는 정상으로 끝나고 로그도 깨끗한데 값만 그대로다.

### 롤백 규칙: 체크 예외는 커밋된다

예외가 메서드 밖으로 나오면 프록시가 종류를 보고 롤백할지 정한다.

| 예외 | 예 | 기본 동작 |
|---|---|---|
| `RuntimeException`의 하위 | `IllegalStateException` | 롤백 |
| `Error`의 하위 | `OutOfMemoryError` | 롤백 |
| 체크 예외 | `IOException`, `Exception`을 상속한 것 | **커밋** |

체크 예외는 `throws`로 선언하거나 `catch`하도록 컴파일러가 강제하는 예외다. Spring은 이것을 부른 쪽이 처리하기로 약속한 업무 결과로 보고, EJB의 관례를 따라 커밋한다. 문제는 개발자가 그런 뜻 없이 체크 예외를 던졌을 때다.

```java
@Transactional
public void lend(Long memberId, Long bookId) throws IOException {
    loanDao.insert(memberId, bookId);
    receiptWriter.write(memberId, bookId);   // IOException이 나면 대출 기록은 커밋됨
}
```

- 롤백하려면 `@Transactional(rollbackFor = IOException.class)`
- 지정한 예외의 하위 클래스에도 적용됨
- 메서드 안에서 `catch`해 버리면 규칙을 볼 일도 없이 커밋됨

### 규칙이 겹칠 때: 가장 가까운 타입이 이긴다

```java
@Transactional(
    rollbackFor = Exception.class,
    noRollbackFor = OverdueException.class
)
```

- `OverdueException`이 나면 두 규칙에 모두 맞지만, 상속 관계에서 더 가까운 `noRollbackFor`가 이겨 커밋
- 다른 예외는 모두 롤백
- 맞는 규칙이 없으면 기본 동작으로 돌아감

`rollbackForClassName`은 이름의 일부만 맞아도 적용된다. `"LoanException"`이라고 적으면 `LoanExceptionV2`도 걸리므로, 클래스를 직접 쓰는 `rollbackFor`가 안전하다.

<br>

## 실무 적용을 생각해보면...

-> 대출 연장 API가 200을 돌려주는데, 다시 조회하면 반납일이 그대로인 경우를 보자.
코드에는 `loan.extend()`가 있고 예외도 없다. 거슬러 올라가니 서비스 클래스에 `@Transactional(readOnly = true)`가 붙어 있고, 나중에 추가한 연장 메서드가 그 설정을 물려받고 있었다.
값이 저장되지 않는데 오류도 없다면, 쿼리보다 **그 메서드에 실제로 적용된 트랜잭션 속성**을 먼저 확인해야 한다.

### 읽기 전용을 기본으로 둘 때: 쓰는 메서드에서 다시 선언한다

```java
@Service
@Transactional(readOnly = true)
public class LoanService {
    public LoanDetail find(Long id) { ... }

    @Transactional                       // readOnly = false로 덮어씀
    public void extend(Long id) { ... }
}
```

- 조회가 많은 서비스에 쓰기 좋은 구조. 메서드의 선언이 클래스의 선언보다 우선함
- 쓰는 메서드에서 `@Transactional`을 빠뜨리면 변경이 조용히 사라지므로, 저장한 뒤 다시 조회해 비교하는 테스트 두기
- 이 테스트에서는 영속성 컨텍스트를 비우고 조회하기. 비우지 않으면 메모리에 남은 바뀐 엔티티가 나와 통과함
- 읽기 전용 메서드에서 쓰는 메서드를 불러도 바깥의 설정을 따름. 조회로 시작해 수정으로 끝나는 흐름이면 바깥부터 쓰기로 열기

### 예외 규칙: 메서드마다 적지 말고 한곳에서 정한다

- 업무 예외를 모두 `RuntimeException`의 하위로 만들면 기본 규칙만으로 롤백됨. [예외 응답을 한곳에서 만드는 방식](../mvc/exception-handler.md)과도 잘 맞음
- 라이브러리가 던지는 체크 예외는 잡아서 런타임 예외로 감싸 다시 던지기. 원래 예외를 원인으로 넣어야 스택이 남음
- Spring 6.2부터는 `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)`로 모든 예외에 롤백하게 바꿀 수 있음
- Kotlin에는 체크 예외를 강제하는 규칙이 없어 `IOException`이 선언 없이 올라옴. Spring 문서도 이때 위 설정을 권함

### 읽기 복제본: readOnly를 보고 조회를 나눠 보낸다

조회가 많아 주 DB가 바쁘면 복제본을 두고 읽기를 보낸다. 이때 `readOnly`가 어느 DB로 갈지 정하는 신호가 된다.

```java
var proxy = new LazyConnectionDataSourceProxy(primaryDataSource);
proxy.setReadOnlyDataSource(replicaDataSource);   // Spring 6.1.2부터
```

- 이 프록시는 첫 쿼리가 나갈 때까지 커넥션을 빌리지 않음. 그때는 읽기 전용인지 이미 정해져 있어 알맞은 DB를 고를 수 있음
- 복제본에는 변경이 조금 늦게 도착함. 방금 연장한 대출을 바로 보여 주는 조회는 주 DB에서 읽기
- 복제본용 풀이 따로 생기므로 두 DB의 연결 수를 각각 계산

세 속성을 묶어 정리하자면, 격리 수준과 `readOnly`는 트랜잭션을 열 때 커넥션과 Hibernate의 동작을 바꾸고, 롤백 규칙은 닫을 때 예외의 종류를 보고 커밋 여부를 정한다.

오류 없이 값이 저장되지 않거나 실패한 작업이 일부만 커밋되어 있을 때는, 앞의 것은 `readOnly`를, 뒤의 것은 예외가 체크 예외인지를 확인해서 쓰는 메서드의 선언과 롤백 규칙을 맞추면 성공과 실패가 DB에 그대로 반영된다. 새 메서드를 만들 때 "데이터를 고치는가", "실패를 어떤 예외로 알리는가" 두 가지를 답해 두면 적어야 할 속성도 함께 정해진다.
