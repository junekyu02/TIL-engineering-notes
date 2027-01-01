# 트랜잭션 전파 단계

트랜잭션 전파는 `@Transactional` 메서드가 또 다른 `@Transactional` 메서드를 불렀을 때, **이미 열려 있는 트랜잭션을 어떻게 할지** 정하는 속성이다.
같이 쓸 수도 있고, 잠시 멈춰 두고 새로 열 수도 있고, 아예 거절할 수도 있다.
일곱 가지 값을 한 번에 훑은 뒤, 실제로 결과가 크게 갈리는 `REQUIRED`, `REQUIRES_NEW`, `NESTED`를 안쪽이 실패하는 경우로 비교한다.

### 전파는 불린 메서드가 정한다

수강 신청을 저장하면서 추천 강의도 함께 저장하는 코드를 보자.

```java
@Service
public class EnrollService {
    @Transactional
    public void enroll(Long studentId, Long courseId) {
        enrollmentDao.insert(studentId, courseId);
        recommendService.save(studentId, courseId);   // 다른 빈의 @Transactional 메서드
    }
}

@Service
public class RecommendService {
    @Transactional(propagation = Propagation.REQUIRED)   // 기본값이라 생략해도 같음
    public void save(Long studentId, Long courseId) { ... }
}
```

- `enroll()`이 시작되면서 트랜잭션이 열리고, 그 상태로 `save()`가 불림
- `save()` 앞의 프록시가 지금 스레드에 열린 트랜잭션이 있는지 확인
- 있으면 `save()`에 적힌 전파 속성대로 처리함. 바깥의 `enroll()`이 정하는 것이 아님

이 판단은 프록시가 하므로, 같은 클래스의 메서드를 직접 부르면 [프록시를 지나지 않아](transactional-internals.md) 무엇을 적어도 효과가 없다.

### 일곱 가지 전파 속성

| 속성 | 열린 트랜잭션이 있으면 | 없으면 |
|---|---|---|
| `REQUIRED` (기본값) | 참여 | 새로 시작 |
| `REQUIRES_NEW` | 멈춰 두고 새로 시작 | 새로 시작 |
| `NESTED` | 세이브포인트를 만들고 그 안에서 실행 | 새로 시작 |
| `SUPPORTS` | 참여 | 트랜잭션 없이 실행 |
| `MANDATORY` | 참여 | 예외 |
| `NOT_SUPPORTED` | 멈춰 두고 트랜잭션 없이 실행 | 트랜잭션 없이 실행 |
| `NEVER` | 예외 | 트랜잭션 없이 실행 |

위의 셋은 언제나 트랜잭션 안에서 실행된다. 아래 넷은 새로 여는 일이 없고, 바깥의 상태에 맞추거나 바깥의 상태를 검사한다.

### 물리 트랜잭션과 논리 트랜잭션

"참여한다"는 말을 이해하려면 트랜잭션을 둘로 나눠 봐야 한다.

- **물리 트랜잭션**: DB 커넥션에서 실제로 시작하고 커밋하는 트랜잭션
- **논리 트랜잭션**: `@Transactional` 메서드 하나하나의 범위

`REQUIRED`끼리 부르면 논리 트랜잭션은 둘이지만 물리 트랜잭션은 하나다. 안쪽 메서드가 끝나도 커밋은 나가지 않고, 처음 연 바깥 메서드가 끝날 때 한 번 나간다.

참여한 메서드는 바깥의 설정도 그대로 따른다. 안쪽에 격리 수준, 타임아웃, `readOnly`를 따로 적어도 조용히 무시된다.

### 안쪽이 실패했을 때: 세 속성의 차이

`save()`가 런타임 예외를 던졌고, `enroll()`이 그것을 `try-catch`로 잡은 경우다.

![안쪽 save()가 실패하고 바깥 enroll()이 예외를 잡았을 때의 비교. REQUIRED는 신청까지 롤백되고, REQUIRES_NEW와 NESTED는 신청이 저장된다](images/propagation-inner-failure.svg)

### REQUIRED: 예외를 잡아도 전체가 롤백된다

안쪽은 물리 트랜잭션의 주인이 아니라서 직접 롤백하지 못한다. 그 대신 "이 트랜잭션은 커밋하면 안 된다"는 rollback-only 표시를 남긴다.

1. 예외가 `save()`의 프록시를 지나가면서 rollback-only 표시가 붙음
2. `enroll()`이 예외를 잡고 정상으로 끝남
3. `enroll()`의 프록시가 커밋을 요청
4. 표시가 있으니 커밋하지 않고 롤백한 뒤 `UnexpectedRollbackException`을 던짐

바깥은 성공했다고 알고 커밋을 요청했는데 실제로는 롤백되었다. 이 사실을 숨기면 부른 쪽이 저장된 줄 알게 되므로 예외로 알려 주는 것이다.

표시는 **예외가 안쪽 프록시를 빠져나갈 때** 붙는다. `save()` 안에서 예외를 잡아 밖으로 내보내지 않으면 표시도 붙지 않는다.

### REQUIRES_NEW: 커넥션을 하나 더 빌려 따로 커밋한다

- 바깥 트랜잭션을 스레드에서 잠시 떼어 두고, 풀에서 새 커넥션을 빌려 시작
- 안쪽이 끝나면 바로 커밋하거나 롤백하고, 바깥을 다시 스레드에 붙임
- 격리 수준, 타임아웃, `readOnly`도 따로 가짐

둘은 DB가 보기에 남남이다. 그래서 바깥이 아직 커밋하지 않은 신청 행은 `READ COMMITTED` 이상의 [격리 수준](../../../DataBase/transaction/isolation-level.md)에서 안쪽 쿼리에 보이지 않는다.

안쪽의 롤백은 바깥에 영향을 주지 않지만, **예외는 다르다.** 예외를 잡지 않으면 그대로 `enroll()`까지 올라가 바깥도 롤백된다. 따로 커밋하는 것과 예외를 잡는 것은 둘 다 필요하다.

### NESTED: 세이브포인트까지만 되돌린다

세이브포인트는 트랜잭션 중간에 찍어 두는 지점이다. 전체를 버리지 않고 그 지점까지만 되돌릴 수 있다.

- 커넥션도 물리 트랜잭션도 하나
- 안쪽이 실패하면 세이브포인트까지 롤백하고 바깥은 계속
- 안쪽이 성공해도 확정은 아님. 마지막에 바깥이 롤백되면 함께 사라짐

쓸 수 있는 곳은 좁다. JDBC의 세이브포인트에 기대는 기능이라 `DataSourceTransactionManager`에서는 되지만, `JpaTransactionManager`는 기본으로 막아 두어 `NestedTransactionNotSupportedException`이 난다. 세이브포인트로 DB의 행은 되돌려도, JPA가 메모리에 들고 있는 엔티티는 되돌리지 못하기 때문이다.

### 세 속성의 선택 기준

| | `REQUIRED` | `REQUIRES_NEW` | `NESTED` |
|---|---|---|---|
| 스레드가 쥐는 커넥션 | 1개 | 2개 | 1개 |
| 안쪽만 롤백 | 안 됨 | 됨 | 됨 |
| 바깥이 롤백되면 안쪽은 | 함께 롤백 | 남음 | 함께 롤백 |
| JPA에서 | 됨 | 됨 | 기본으로 막힘 |
| 어울리는 일 | 함께 성공하거나 실패해야 하는 일 | 바깥의 결과와 상관없이 남길 기록 | JDBC 배치에서 실패한 몇 건만 건너뛰기 |

<br>

## 실무 적용을 생각해보면...

-> 수강 신청에 추천 강의 저장을 덧붙이면서, 추천은 실패해도 괜찮으니 `try-catch`로 감싸 두었다고 가정하자.
그런데 추천 저장이 실패한 날 신청까지 모두 사라지고, 로그에는 `...because it has been marked as rollback-only`만 남았다.
안쪽이 기본값 `REQUIRED`라 같은 트랜잭션에 표시를 남긴 것이다. 여기서는 예외 처리보다 **두 작업이 함께 되돌아가야 하는 사이인지**를 먼저 정해야 한다.

### 실패해도 되는 작업: 트랜잭션 밖으로 빼는 것이 먼저다

- `REQUIRES_NEW`로 바꾸고 바깥에서 예외를 잡으면 신청은 지켜짐. 그 대신 요청 하나가 커넥션을 두 개 씀
- 요청이 몰리면 모든 스레드가 첫 커넥션을 쥔 채 두 번째를 기다리는 [커넥션 풀의 교착](../data-access/hikaricp.md)이 생길 수 있음
- 트랜잭션이 없는 메서드에서 둘을 차례로 부르면, 첫 커넥션을 반납한 뒤 다음 것을 빌리므로 한 번에 하나면 충분

```java
// EnrollFacade: @Transactional을 붙이지 않는다
public void enroll(Long studentId, Long courseId) {
    enrollService.enroll(studentId, courseId);          // 여기서 커밋이 끝남
    try {
        recommendService.save(studentId, courseId);     // 별도의 트랜잭션
    } catch (RuntimeException e) {
        log.warn("추천 저장 실패 courseId={}", courseId, e);
    }
}
```

- 이 방법은 신청이 커밋된 뒤 서버가 꺼지면 추천이 빠짐. 빠져도 되는 일에만 쓰기

### 실패 기록: 바깥이 롤백돼도 남아야 하면 REQUIRES_NEW

- 신청이 거절된 이유를 테이블에 남기는 경우. 같은 트랜잭션에 저장하면 신청과 함께 기록도 사라짐
- 기록하는 메서드를 다른 빈에 두고 `REQUIRES_NEW`를 붙이기
- 여기서도 신청을 마친 바깥 계층에서 기록할 수 있으면 커넥션 하나로 끝남
- 성공 기록에는 쓰지 않기. 먼저 커밋된 뒤 바깥이 롤백되면, 없는 신청이 성공으로 남음

### 락 대기: 바깥이 잠근 행을 안쪽이 건드리면 스스로 멈춘다

- 바깥에서 `UPDATE`한 강의 행을 `REQUIRES_NEW` 메서드가 다시 `UPDATE`하면, 안쪽은 바깥의 락을 기다리고 바깥은 안쪽이 끝나기를 기다림
- 방금 `INSERT`한 신청 행을 안쪽에서 외래 키로 참조해도 같은 일이 생김. InnoDB가 외래 키를 검사하며 부모 행에 공유 락을 걸기 때문
- DB에는 한쪽만 기다리는 것으로 보여 [데드락](../../../DataBase/transaction/deadlock.md)으로 잡히지 않고, `innodb_lock_wait_timeout`의 기본값인 50초를 채운 뒤에야 실패
- 안쪽에서는 바깥이 건드린 행을 쓰지 않기

### 전파 확인: 로그 문구와 MANDATORY

- `logging.level.org.springframework.orm.jpa=DEBUG`를 켜면 어느 쪽으로 갔는지 보임

| 로그 | 뜻 |
|---|---|
| `Participating in existing transaction` | 참여함 |
| `Suspending current transaction, creating new transaction` | 새로 시작함 |
| `marking existing transaction as rollback-only` | 안쪽이 실패해 표시를 남김 |

- 좌석 차감처럼 혼자 실행되면 안 되는 메서드에는 `MANDATORY`를 붙이기. 트랜잭션 없이 부르는 순간 예외가 나서 실수가 바로 드러남

전파 속성을 한 줄로 정리하자면, 이미 열린 트랜잭션에 들어가 운명을 같이할지, 커넥션을 따로 얻어 결과를 나눌지를 불린 메서드가 정하는 것이다.

부가 작업의 실패가 본 작업까지 되돌리는 문제를 만나면, `try-catch`를 더하기 전에 두 작업의 트랜잭션을 나누고, 가능하면 차례로 실행해서 커넥션 하나로도 본 작업이 지켜지게 하는 쪽부터 검토한다. 메서드를 부르는 줄마다 "이것이 실패하면 앞에서 한 일도 없던 일이 되어야 하는가"라고 물으면 속성은 대개 그 답을 따라 정해진다.
