# @Transactional의 동작 원리

`@Transactional`은 메서드 하나를 DB 트랜잭션 하나로 묶어 달라는 표시다.
표시 자체는 아무 일도 하지 않는다. 실제로 트랜잭션을 열고 닫는 것은 Spring이 원래 객체 앞에 세워 둔 프록시다.
프록시가 언제 만들어지고, 호출 한 번에 무엇을 하며, 어떤 호출에서는 왜 동작하지 않는지를 순서대로 따라가 본다.

### 직접 쓴다면: 업무 코드가 트랜잭션 코드에 묻힌다

판매자 한 명의 정산을 저장하는 일을 JDBC로만 쓰면 이런 모양이 된다. 잔액을 늘리는 쿼리와 정산 기록을 남기는 쿼리가 [함께 확정되어야](../../../DataBase/transaction/transaction-acid.md) 한다.

```java
Connection con = dataSource.getConnection();
try {
    con.setAutoCommit(false);              // 트랜잭션 시작
    balanceDao.increase(con, sellerId, amount);
    settlementDao.insert(con, sellerId, amount);
    con.commit();
} catch (Exception e) {
    con.rollback();
    throw e;
} finally {
    con.close();                           // 풀에 반납
}
```

- 업무 코드는 두 줄인데 나머지가 모두 트랜잭션 관리
- 같은 트랜잭션에 묶으려고 `con`을 메서드마다 넘겨야 함
- 이 틀이 서비스 메서드마다 되풀이됨

`@Transactional`은 이 가운데 두 가지를 없앤다. 되풀이되는 틀은 **프록시**가 맡고, `con`을 넘기는 일은 **ThreadLocal**이 대신한다.

### 프록시: 원래 객체 대신 호출을 받는다

프록시는 원래 객체와 같은 타입으로 만들어진 대리 객체다. 부르는 쪽은 프록시인 줄 모르고 쓴다.

```java
@Service
public class SettlementService {
    @Transactional
    public void settle(Long sellerId, long amount) {
        balanceDao.increase(sellerId, amount);
        settlementDao.insert(sellerId, amount);
    }
}
```

- 컨트롤러에 주입되는 것은 `SettlementService`가 아니라 이것을 상속한 `SettlementService$$SpringCGLIB$$0` 같은 클래스의 객체
- 이 객체의 `settle()`은 트랜잭션을 연 뒤 원래 객체의 `settle()`을 부름
- 원래 객체가 끝나면 커밋하거나 롤백함

프록시를 만드는 방법은 둘이다. 인터페이스를 구현해 만드는 JDK 동적 프록시와, 클래스를 상속해 만드는 CGLIB이다. Spring Boot는 따로 설정하지 않으면 CGLIB을 쓴다. 상속해서 메서드를 재정의하는 방식이라는 점이 뒤에서 볼 제약의 원인이 된다.

### 프록시가 만들어지는 때: 애플리케이션이 뜰 때

프록시는 요청이 올 때가 아니라 빈을 만드는 과정에서 한 번 만들어진다.

1. Spring이 `SettlementService` 객체를 만들고 의존성을 채움
2. 빈 후처리기가 이 객체를 검사함. 빈 후처리기는 완성된 빈을 등록하기 전에 손볼 기회를 갖는 객체
3. 클래스나 메서드에 `@Transactional`이 있으면 프록시를 만들어 원래 객체를 감쌈
4. 컨테이너에는 원래 객체 대신 프록시가 등록됨

애너테이션은 메서드와 클래스에 모두 붙일 수 있고, 둘 다 있으면 메서드의 것이 우선한다.

### 호출 한 번의 순서: 시작, 실행, 커밋 또는 롤백

![컨트롤러의 호출이 프록시, 트랜잭션 매니저, 원래 객체, DB를 지나는 순서. 프록시가 원래 객체의 앞뒤에서 트랜잭션을 열고 닫는다](images/transactional-internals-sequence.svg)

1. 컨트롤러가 `settle()`을 부르면 프록시가 받아 `TransactionInterceptor`에 넘김
2. 인터셉터가 애너테이션의 속성을 읽고 트랜잭션 매니저에게 시작을 요청
3. 매니저가 풀에서 커넥션을 빌려 자동 커밋을 끄고, **지금 스레드에 묶어 둠**
4. 원래 객체의 `settle()`이 실행되고, 안의 쿼리는 묶어 둔 커넥션으로 나감
5. 정상으로 끝나면 커밋. 예외가 나오면 롤백할 예외인지 보고 롤백하거나 커밋
6. 스레드에서 커넥션을 떼고 풀에 반납

5번에서 보듯 커밋은 메서드의 마지막 줄이 아니라 **메서드가 끝난 다음**에 일어난다. 커밋하다가 나는 오류를 `settle()` 안의 `try-catch`로 잡을 수 없는 까닭이다.

### 커넥션을 넘기지 않아도 되는 이유: ThreadLocal

`balanceDao`와 `settlementDao`는 서로를 모르는데 같은 커넥션을 쓴다. 사이를 잇는 것이 `TransactionSynchronizationManager`다.

- 커넥션을 `ThreadLocal`에 보관함. `ThreadLocal`은 스레드마다 값을 따로 갖는 변수
- `JdbcTemplate`이나 JPA는 커넥션이 필요할 때 여기부터 확인
- 묶인 커넥션이 있으면 그것을 쓰고, 없으면 풀에서 새로 빌림. `JdbcTemplate`이라면 쿼리 하나를 보내고 바로 반납

열쇠가 스레드이므로 **트랜잭션의 범위도 스레드 하나를 넘지 못한다.** 메서드 안에서 새 스레드를 띄우면, 그 스레드에는 묶인 커넥션이 없다.

### 트랜잭션 매니저: 기술마다 다른 시작과 커밋

프록시는 `PlatformTransactionManager`라는 인터페이스만 부른다. 실제로 여는 방법은 구현체가 안다.

| 구현체 | 쓰는 곳 | 스레드에 묶는 것 |
|---|---|---|
| `DataSourceTransactionManager` | `JdbcTemplate`, MyBatis | 커넥션 |
| `JpaTransactionManager` | JPA | `EntityManager`와 커넥션 |

- JPA를 쓰면 Spring Boot가 `JpaTransactionManager`를 등록함. 커넥션도 함께 묶으므로, 같은 DB를 쓰는 `JdbcTemplate` 쿼리도 한 트랜잭션에 들어감
- 매니저 하나는 DB 하나만 맡음. DB가 둘이면 `@Transactional`을 붙여도 다른 쪽 DB의 쿼리는 쿼리마다 따로 커밋됨

### 트랜잭션이 시작되지 않는 호출

프록시를 거치지 않거나, 프록시가 메서드를 재정의할 수 없으면 애너테이션은 무시된다. 오류도 나지 않는다.

| 경우 | 까닭 |
|---|---|
| 같은 클래스의 메서드를 직접 부름 | `this`는 원래 객체라 프록시를 지나지 않음 |
| `private` 메서드 | 상속한 클래스가 재정의할 수 없음 |
| `final` 메서드 | 위와 같음 |
| `@PostConstruct` 안 | 프록시가 준비되기 전에 실행됨 |
| `new`로 만든 객체 | Spring의 빈이 아니라 프록시가 없음 |

`protected`나 접근 제한자가 없는 메서드는 Spring 6.0부터 클래스를 상속하는 프록시에서 적용된다. 그보다 앞선 버전에서는 `public`만 된다.

<br>

## 실무 적용을 생각해보면...

-> `settle()`에 분명히 `@Transactional`을 붙였는데, 실패한 정산에서 잔액만 늘고 기록은 없는 상황을 그려 보자.
따라가 보니 배치가 부른 것은 같은 클래스의 `settleAll()`이고, 그 안의 반복문이 `settle()`을 직접 부르고 있었다.
프록시를 지나지 않았으니 트랜잭션은 열린 적이 없고 쿼리마다 따로 커밋되었다. 이럴 때는 속성값보다 **그 호출이 프록시를 거쳤는지**를 먼저 봐야 한다.

### 같은 클래스 안의 호출: 클래스를 나누거나 TransactionTemplate을 쓴다

- `settle()`을 다른 빈으로 옮기는 것이 기본. 빈에서 빈으로 가는 호출은 프록시를 거침
- 클래스를 나누기 애매하면 `TransactionTemplate`으로 범위를 직접 적기

```java
public void settleAll(List<Settlement> targets) {
    for (Settlement s : targets) {
        transactionTemplate.executeWithoutResult(status -> save(s));   // 한 건이 트랜잭션 하나
    }
}
```

- `@Transactional`은 코드가 깔끔한 대신 단위가 메서드이고, `TransactionTemplate`은 코드가 늘지만 필요한 몇 줄만 묶을 수 있음
- `settleAll()`에 `@Transactional`을 붙이는 것은 다른 선택. 전체가 트랜잭션 하나가 되어, 한 건이 실패하면 모두 롤백됨

### 비동기 처리: 스레드가 바뀌면 트랜잭션도 끊긴다

- `@Async` 메서드나 `CompletableFuture`에 넘긴 작업은 다른 스레드에서 돌아, 부른 쪽의 트랜잭션에 들어가지 않음
- 부른 쪽이 롤백되어도 그 작업이 저장한 것은 남음
- 부른 쪽이 아직 커밋하지 않았다면, 그 작업은 방금 저장한 행을 조회하지 못할 수 있음
- 함께 확정되어야 하는 쿼리는 한 스레드에 두고, 나눠도 되는 일만 비동기로 보내기

### 커밋된 뒤에 할 일: 알림과 메시지는 AFTER_COMMIT으로 미룬다

메서드의 마지막 줄에서 알림을 보내면 아직 커밋 전이다. 커밋이 실패하면 없는 정산을 알리게 된다.

- 메서드 안에서는 이벤트만 발행하고, `@TransactionalEventListener`가 붙은 메서드에서 알림을 보내기. 기본 시점이 커밋 직후
- 트랜잭션이 없는 곳에서 발행하면 이 리스너는 불리지 않음
- 커밋 직후 서버가 꺼지면 알림은 사라짐. 꼭 보내야 하면 보낼 내용을 같은 트랜잭션에서 테이블에 저장해 두고 따로 발송하기

### 적용 확인: 트랜잭션 이름을 로그로 본다

- `logging.level.org.springframework.orm.jpa=DEBUG`를 켜면 `Creating new transaction with name [...]`에 클래스와 메서드 이름이 찍힘. JDBC만 쓰면 `org.springframework.jdbc.support`
- 코드 안에서는 `TransactionSynchronizationManager.isActualTransactionActive()`로 확인
- 테스트 클래스에 `@Transactional`을 붙이면 테스트가 연 트랜잭션에 가려 이 문제가 드러나지 않음. 롤백을 확인하는 테스트에서는 빼기

지금까지의 과정을 정리하자면, `@Transactional`은 프록시가 메서드의 앞뒤에서 트랜잭션을 열고 닫고, 그 사이의 쿼리들이 스레드에 묶인 커넥션 하나를 함께 쓰는 구조다.

애너테이션을 붙였는데도 일부만 저장된 데이터가 나온다면, 호출이 프록시를 지났는지와 스레드가 중간에 바뀌지 않았는지를 확인하고, 빈을 나누거나 범위를 직접 적어 한 묶음이 정말 한 트랜잭션에서 끝나게 고친다. "누가 이 메서드를 부르고, 어느 스레드에서 도는가", 이 두 물음이면 대부분의 원인이 좁혀진다.
