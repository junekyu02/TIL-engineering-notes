# 격리 수준과 이상 현상 재현

격리 수준은 동시에 실행되는 트랜잭션이 **서로의 변경을 어디까지 볼 수 있는지를 정하는 설정**이다.
낮추면 기다림이 줄어 많은 요청을 처리하지만, 혼자 실행할 때는 생기지 않던 이상 현상이 나타난다.
이 글에서는 이상 현상 세 가지를 두 세션의 실행 순서로 재현해 보고, 네 가지 격리 수준이 각각 어디까지 막는지, MySQL과 PostgreSQL은 무엇이 다른지를 정리한다.

### 재현 준비: 두 세션과 격리 수준 설정

격리성은 [ACID](transaction-acid.md) 가운데 유일하게 정도를 고를 수 있게 열어 둔 성질이다. 터미널 두 개로 같은 DB에 접속하고, 읽는 쪽인 A의 격리 수준을 바꿔 가며 비교한다.

```sql
SELECT @@transaction_isolation;                            -- 지금 수준 확인
SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;  -- 이 세션의 다음 트랜잭션부터 적용
```

아래 표는 위에서 아래로 시간이 흐른다. 표의 결과는 MySQL과 PostgreSQL 공식 문서의 동작 설명에 맞춰 적었고, 이 글에서 직접 돌려 보지는 않았다.

### Dirty Read: 커밋하지 않은 값을 읽는다

A는 `READ UNCOMMITTED`로 둔다.

| 순서 | 세션 A | 세션 B |
|---|---|---|
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | | `UPDATE product SET price = 18000 WHERE product_id = 2;` |
| 3 | `SELECT price FROM product WHERE product_id = 2;` → **18000** | |
| 4 | | `ROLLBACK;` |

- B가 취소했으니 18000은 한 번도 확정된 적이 없는 값
- 그런데 A는 이미 그 값으로 할인 금액을 계산했을 수 있음
- 읽은 값의 근거가 사라졌는데도 A는 그 사실을 알 방법이 없음

### Non-Repeatable Read: 같은 행을 다시 읽으니 값이 다르다

A를 `READ COMMITTED`로 올리면 Dirty Read는 사라진다. 이번에는 B가 커밋까지 한다.

| 순서 | 세션 A | 세션 B |
|---|---|---|
| 1 | `START TRANSACTION;` | |
| 2 | `SELECT price ... WHERE product_id = 2;` → 20000 | |
| 3 | | `UPDATE product SET price = 18000 WHERE product_id = 2;` (자동 커밋) |
| 4 | `SELECT price ... WHERE product_id = 2;` → **18000** | |

- 둘 다 확정된 값이므로 Dirty Read와는 다름
- 문제는 A의 한 트랜잭션 안에서 앞뒤 계산의 기준이 달라진다는 것

### Phantom Read: 같은 조건으로 다시 읽으니 행의 수가 다르다

| 순서 | 세션 A | 세션 B |
|---|---|---|
| 1 | `START TRANSACTION;` | |
| 2 | `SELECT COUNT(*) FROM product WHERE category = '입력장치';` → 2 | |
| 3 | | `INSERT INTO product (name, category, price) VALUES ('트랙패드', '입력장치', 90000);` |
| 4 | 같은 `SELECT COUNT(*)` → **3** | |

- Non-Repeatable Read는 **있던 행의 값**이 바뀌는 것, Phantom Read는 **조건에 맞는 행의 집합**이 바뀌는 것
- 이미 있는 행을 잠가 두는 것만으로는 막을 수 없음. 새로 들어올 행은 아직 없어서 잠글 대상이 없기 때문

### 네 가지 격리 수준: 어디까지 막는가

SQL 표준은 어떤 현상이 생기면 안 되는지로 네 수준을 정의한다.

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| `READ UNCOMMITTED` | 생김 | 생김 | 생김 |
| `READ COMMITTED` | 막음 | 생김 | 생김 |
| `REPEATABLE READ` | 막음 | 막음 | 생길 수 있음 |
| `SERIALIZABLE` | 막음 | 막음 | 막음 |

같은 순서의 읽기 세 번이 MySQL에서 수준마다 어떻게 보이는지 나란히 놓으면 이렇다.

![A가 가격을 세 번 읽는 동안 B가 값을 바꾸고 커밋할 때, 네 가지 격리 수준에서 A가 보는 값](images/isolation-level-timeline.svg)

`READ COMMITTED`와 `REPEATABLE READ`의 차이는 **언제의 데이터를 보느냐**다. 앞의 것은 `SELECT`를 실행할 때마다 그 순간까지 커밋된 상태를 새로 찍어서 보고, 뒤의 것은 트랜잭션에서 처음 읽을 때 찍은 상태를 끝까지 쓴다. 이렇게 찍어 둔 상태를 스냅샷이라고 부른다.
맨 아래 `SERIALIZABLE`에서는 A가 읽은 행에 잠금이 걸려 B의 `UPDATE`가 멈춰 있고, B는 A가 끝난 다음에야 커밋할 수 있다.

### MySQL과 PostgreSQL의 차이: 기본값과 REPEATABLE READ의 동작

표준은 최소한만 정해 두어서, 이름이 같아도 DBMS마다 실제 동작이 다르다.

| | MySQL(InnoDB) | PostgreSQL |
|---|---|---|
| 기본 수준 | `REPEATABLE READ` | `READ COMMITTED` |
| `READ UNCOMMITTED` | Dirty Read가 생김 | `READ COMMITTED`처럼 동작 |
| `REPEATABLE READ`의 Phantom Read | 일반 `SELECT`에서는 보이지 않음 | 생기지 않음 |
| `REPEATABLE READ`에서 남이 먼저 바꾼 행을 고치면 | 최신 값 위에 그대로 고침 | 오류를 내고 롤백, 처음부터 재시도 |
| `SERIALIZABLE` | 일반 `SELECT`도 공유 잠금을 걸어 기다리게 함 | 기다리게 하지 않고, 충돌을 발견하면 한쪽을 롤백 |

### InnoDB의 REPEATABLE READ: 일반 읽기는 스냅샷, 잠금 읽기는 최신 값

InnoDB에서는 같은 트랜잭션 안에서도 쿼리의 종류에 따라 보는 시점이 다르다.

- **일반 `SELECT`**: 잠금 없이 스냅샷을 읽음. 남이 커밋해도 보이지 않음
- **`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`**: 스냅샷이 아니라 최신 데이터를 대상으로 하고 잠금을 검

그래서 일반 `SELECT`로 2행을 본 뒤 같은 조건으로 `UPDATE`했는데 3행이 바뀌는 일이 생길 수 있다. 이것을 막으려면 처음부터 `FOR UPDATE`로 읽어야 한다. 이때 InnoDB는 읽은 행뿐 아니라 **행과 행 사이의 빈 자리**까지 잠가서(넥스트 키 락), 그 범위에 새 행이 들어오지 못하게 한다.

<br>

## 실무 적용을 생각해보면...

-> 재고가 1개 남은 상품에 주문 두 건이 거의 동시에 들어오면 어떻게 될까.
두 트랜잭션이 모두 재고 1을 읽고, 둘 다 "살 수 있다"고 판단해 0으로 고친다. 재고는 0인데 주문은 두 건이다.
MySQL의 기본 수준인 `REPEATABLE READ`에서도 이 일은 막히지 않는다. 살펴볼 곳은 격리 수준의 이름보다 **읽은 값으로 판단한 다음 쓰는 코드**다.

### 재고 차감: 읽고 계산해서 쓰면 한쪽의 변경이 사라진다

- 애플리케이션에서 `stock`을 읽어 1을 뺀 다음 `SET stock = 0`으로 쓰면, 나중에 쓴 쪽이 앞의 것을 덮어씀(갱신 손실)
- 판단과 변경을 쿼리 하나로 합치면 해결됨

```sql
UPDATE product SET stock = stock - 1 WHERE product_id = 2 AND stock >= 1;
```

- 둘째 트랜잭션은 첫째가 커밋할 때까지 기다렸다가 최신 값 0을 보고, 바뀐 행 0개로 끝남
- 바뀐 행이 0개면 품절로 처리
- 읽은 뒤에 복잡한 판단이 필요하면 `SELECT ... FOR UPDATE`로 읽거나, 버전 컬럼을 비교하는 방법을 씀

### READ COMMITTED와 REPEATABLE READ: 필요한 것이 최신 값인지 고정된 값인지로 고른다

| | READ COMMITTED | REPEATABLE READ (InnoDB) |
|---|---|---|
| 얻는 것 | 빈 자리를 거의 잠그지 않아 `INSERT`가 덜 기다림 | 트랜잭션 내내 같은 데이터를 봄 |
| 내주는 것 | 두 번 읽으면 값이 달라질 수 있음 | 범위를 잠그는 쿼리가 다른 `INSERT`를 막음 |

- 요청마다 짧게 읽고 쓰는 API라면 한 트랜잭션에서 같은 행을 다시 읽는 일이 적어, `READ COMMITTED`로도 충분한 경우가 많음
- 낮추기 전에, 한 트랜잭션에서 두 번 읽고 비교하는 코드가 있는지 확인
- MySQL에서 `READ COMMITTED`를 쓰면 바이너리 로그는 행 단위 형식만 지원됨

### 정산과 리포트: 여러 쿼리가 같은 시점을 봐야 한다

- 합계를 구하는 쿼리와 상세 목록을 읽는 쿼리 사이에 주문이 들어오면, `READ COMMITTED`에서는 둘의 숫자가 맞지 않음
- 이런 작업만 `REPEATABLE READ`로 묶으면 모든 쿼리가 같은 스냅샷을 봄
- 다만 오래 열어 두면 InnoDB가 이전 버전의 데이터를 지우지 못하고 계속 쌓아 두므로, 작업을 나누어 짧게 끝냄

### 수준을 바꿀 때: 전체 설정보다 필요한 트랜잭션에만 적용한다

- Spring에서는 `@Transactional(isolation = Isolation.REPEATABLE_READ)`로 하나만 지정. 적지 않으면 DB의 기본값을 따름
- MySQL에서 PostgreSQL로 옮기면 코드가 같아도 기본 수준이 달라지므로, 기본값에 기대던 곳을 먼저 찾음
- `SERIALIZABLE`은 기다림이나 롤백이 늘어나니, 실패했을 때 트랜잭션을 처음부터 다시 실행하는 코드와 함께 적용

여기까지를 정리하자면, 격리 수준은 동시에 실행되는 트랜잭션의 변경을 언제부터 볼지를 정하고, 높일수록 이상 현상이 줄어드는 대신 기다림과 재시도가 늘어난다.

동시에 몰리는 요청에서 수량이나 잔액이 어긋난다면 격리 수준을 올리는 것으로 끝내지 말고, 읽고 판단해서 쓰는 구간을 찾아 조건을 건 `UPDATE`나 잠금 읽기로 바꿔 한 번에 하나씩만 통과하게 만든다. 코드를 읽다가 `SELECT` 다음에 `UPDATE`가 나오면, 그 사이에 다른 트랜잭션이 끼어들어도 괜찮은지를 따져 보는 데서 시작할 수 있다.
