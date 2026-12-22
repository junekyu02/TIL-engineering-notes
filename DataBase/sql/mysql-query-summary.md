# MySQL 쿼리문 정리

쿼리문은 DBMS에 **무엇을 만들고, 넣고, 읽고, 고치고, 지울지**를 요청하는 SQL 문장이다.
이 글에서는 상품 테이블 하나를 만들어서 `INSERT`, `SELECT`, `UPDATE`, `DELETE`를 차례로 써 보며, MySQL에서 자주 쓰는 문장의 꼴과 주의할 점을 한곳에 모아 정리한다.
절마다의 자세한 내용보다 전체를 한 번 훑는 데 목적이 있다.

### SQL 문장의 갈래: DDL, DML, DCL, TCL

SQL 문장은 하는 일에 따라 네 갈래로 나눈다.

| 갈래 | 하는 일 | 문장 |
|---|---|---|
| DDL | 테이블 같은 구조를 만들고 바꾸고 없앰 | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | 행을 넣고 읽고 고치고 지움 | `INSERT`, `SELECT`, `UPDATE`, `DELETE` |
| DCL | 계정의 권한을 주고 거둠 | `GRANT`, `REVOKE` |
| TCL | 트랜잭션을 확정하거나 되돌림 | `COMMIT`, `ROLLBACK` |

![product 테이블 하나에 INSERT, SELECT, UPDATE, DELETE가 작용하는 자리](images/mysql-query-summary-crud.svg)

네 문장이 테이블의 어디에 작용하는지를 그린 그림이다. `SELECT`는 읽기만 하고, 나머지 셋은 행을 더하거나 고치거나 지운다.

### CREATE TABLE: 컬럼과 제약 조건을 선언해 테이블 만들기

```sql
CREATE TABLE product (
    product_id BIGINT       NOT NULL AUTO_INCREMENT,
    name       VARCHAR(100) NOT NULL,
    category   VARCHAR(50)  NOT NULL,
    price      INT          NOT NULL,
    stock      INT          NOT NULL DEFAULT 0,
    created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (product_id)
);
```

- 컬럼마다 이름, 자료형, 제약 조건을 차례로 적음
- `NOT NULL`: 값이 비어 있는 행을 거절
- `DEFAULT`: 값을 주지 않았을 때 대신 들어갈 값
- `AUTO_INCREMENT`: 값을 주지 않으면 다음 번호를 자동으로 붙임
- `PRIMARY KEY`: 행을 구별하는 [기본키](../basics/key.md)를 지정

### INSERT: 행 추가하기

```sql
INSERT INTO product (name, category, price, stock)
VALUES ('키보드', '입력장치', 45000, 12),
       ('마우스', '입력장치', 20000, 30),
       ('모니터', '디스플레이', 230000, 0);
```

- 컬럼 목록을 적고, 같은 순서로 값을 적음
- `VALUES` 뒤에 괄호를 쉼표로 이으면 여러 행을 한 문장으로 넣을 수 있음
- 목록에 적지 않은 컬럼에는 기본값이 들어감 (`product_id`에는 다음 번호, `created_at`에는 현재 시각)
- 방금 붙은 번호는 `SELECT LAST_INSERT_ID();`로 확인

컬럼 목록을 빼고 `INSERT INTO product VALUES (...)`로도 쓸 수 있지만, 그러면 모든 컬럼의 값을 테이블에 선언된 순서대로 적어야 한다. 나중에 컬럼이 추가되면 문장이 깨지므로 목록을 적는 쪽이 안전하다.

기본키나 `UNIQUE` 값이 기존 행과 겹치면 오류가 난다. 이때 문장 끝에 `ON DUPLICATE KEY UPDATE stock = 20`처럼 붙이면, 넣는 대신 기존 행을 고친다.

### SELECT: 절마다 하는 일과 적는 순서

`SELECT`는 절이 여러 개이고 **적는 순서가 정해져 있다**.

```sql
SELECT category, COUNT(*) AS cnt, AVG(price) AS avg_price
FROM product
WHERE stock > 0
GROUP BY category
HAVING COUNT(*) >= 2
ORDER BY avg_price DESC
LIMIT 10;
```

| 절 | 하는 일 |
|---|---|
| `SELECT` | 결과에 담을 컬럼과 계산식. `AS`로 이름을 붙임 |
| `FROM` | 읽을 테이블 |
| `WHERE` | 행을 거르는 조건 |
| `GROUP BY` | 같은 값을 가진 행끼리 묶음 |
| `HAVING` | 묶은 그룹을 거르는 조건 |
| `ORDER BY` | 정렬 기준. `ASC`는 오름차순, `DESC`는 내림차순 |
| `LIMIT` | 돌려줄 행의 수 |

위 쿼리는 "재고가 있는 상품을 카테고리별로 묶어, 상품이 둘 이상인 카테고리의 평균 가격을 높은 순으로 10개까지" 읽는다.

여기서 `WHERE`와 `HAVING`이 헷갈리기 쉬운데, 거르는 대상이 다르다.

- `WHERE`는 묶기 전의 **행**을 거름. 그래서 `COUNT`, `AVG` 같은 집계 함수를 쓸 수 없음
- `HAVING`은 묶은 뒤의 **그룹**을 거름. 집계 함수로 조건을 걸 수 있음
- 행 단위로 걸 수 있는 조건은 `WHERE`에 적어야 묶을 행 자체가 줄어듦

적는 순서와 DBMS가 처리하는 순서는 다르다. `SELECT`를 맨 앞에 적지만 처리는 `FROM`과 `WHERE`가 먼저다. 이 차이는 SELECT 문의 실행 순서에서 따로 다룬다.

자주 쓰는 조건과 `LIMIT`의 꼴이다. 조인과 서브쿼리는 각자의 글에서 다룬다.

- 범위와 목록: `price BETWEEN 10000 AND 50000`, `category IN ('입력장치', '영상장치')`
- 문자열 패턴: `name LIKE '키%'` (`%`는 글자 0개 이상, `_`는 글자 하나)
- 여러 조건: `AND`, `OR`, `NOT`으로 이음
- 건너뛰고 읽기: `LIMIT 20, 10` 또는 `LIMIT 10 OFFSET 20` (앞의 20개를 건너뛰고 10개. 건너뛰는 수는 0부터 셈)

### UPDATE와 DELETE: WHERE에 맞는 행을 고치고 지우기

```sql
UPDATE product SET price = 18000, stock = stock + 10 WHERE product_id = 2;

DELETE FROM product WHERE product_id = 3;
```

- `UPDATE`는 `SET`에 바꿀 컬럼과 값을 쉼표로 이어 적음. 지금 값을 써서 계산할 수도 있음 (`stock = stock + 10`)
- `DELETE`는 행 전체를 지우므로 컬럼을 적지 않음
- 둘 다 **`WHERE`가 없으면 테이블의 모든 행**에 적용됨
- 실행하면 영향을 받은 행의 수가 돌아오므로, 예상한 수와 같은지 확인

모든 행을 지우는 방법으로 `TRUNCATE TABLE product;`도 있다. 결과는 `WHERE` 없는 `DELETE`와 비슷해 보이지만 성격이 다르다.

- `TRUNCATE`는 DDL로 분류되고, 실행하면 되돌릴 수 없음
- `AUTO_INCREMENT` 번호가 처음 값으로 돌아감
- `DELETE`는 DML이라 트랜잭션 안에서 실행했다면 `ROLLBACK`으로 되돌릴 수 있음

### MySQL의 따옴표와 NULL: 문자열, 식별자, IS NULL

- 문자열은 작은따옴표로 감쌈: `'키보드'`
- MySQL은 기본 설정에서 큰따옴표도 문자열로 받지만, `ANSI_QUOTES` 모드에서는 큰따옴표가 식별자를 뜻하게 됨. 그래서 문자열에는 작은따옴표만 쓰는 편이 안전함
- 테이블과 컬럼 이름은 백틱으로 감쌈: `` `order` `` (이름이 예약어와 겹칠 때 필요)

NULL은 "값이 없음"을 나타내는 표시이고, 0이나 빈 문자열과 다르다.

- `=`, `<>`로는 NULL을 찾을 수 없음. `WHERE category = NULL`은 어떤 행도 돌려주지 않음
- NULL인 행은 `IS NULL`, 아닌 행은 `IS NOT NULL`로 찾음
- `GROUP BY`에서는 NULL끼리 한 그룹으로 묶임
- `ORDER BY`에서는 오름차순일 때 NULL이 맨 앞에 옴

### autocommit: 문장 하나가 곧 트랜잭션 하나

MySQL은 새로 연결하면 autocommit이 켜진 상태로 시작한다.

- `INSERT`, `UPDATE`, `DELETE`를 실행하면 오류가 없는 한 그 자리에서 확정됨
- 여러 문장을 묶어서 함께 확정하거나 되돌리려면 `START TRANSACTION;`으로 시작해서 `COMMIT;` 또는 `ROLLBACK;`으로 끝냄
- `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE` 같은 DDL은 실행하는 순간 앞의 변경까지 함께 확정함

<br>

## 실무 적용을 생각해보면...

-> 가령 운영 DB에 접속해서 2번 상품의 가격만 고치려다가, `UPDATE product SET price = 18000;`까지만 쓰고 실행했다고 하자.
`WHERE`가 없으니 모든 상품의 가격이 18000원이 되고, autocommit이 켜져 있어서 `ROLLBACK`으로도 돌아가지 않는다.
쿼리문은 문법이 단순한 만큼 **문장 하나가 건드리는 범위**를 실행하기 전에 확인하는 습관이 더 중요하다.

### UPDATE와 DELETE: 실행하기 전에 같은 조건의 SELECT로 대상을 확인한다

- 같은 `WHERE`로 `SELECT COUNT(*)`를 먼저 실행해서 몇 행이 걸리는지 확인
- `START TRANSACTION;`을 먼저 실행하고, 영향을 받은 행의 수가 예상과 같을 때만 `COMMIT;`
- `mysql` 클라이언트를 `--safe-updates` 옵션으로 실행하면, 키 조건도 `LIMIT`도 없는 `UPDATE`와 `DELETE`를 오류로 막아 줌

### SELECT *: 화면에 쓰는 컬럼만 적는다

- `SELECT *`는 쓰지 않는 컬럼까지 전부 읽어서 네트워크로 보냄
- 본문처럼 긴 텍스트 컬럼이 있는 테이블에서 목록 화면을 그릴 때 차이가 커짐
- 테이블에 컬럼이 추가되면 결과의 모양이 따라 바뀌므로, 필요한 컬럼을 이름으로 적어 둠

### 목록 조회: 정렬 기준에 겹치지 않는 컬럼을 넣는다

상품 목록을 `ORDER BY price DESC LIMIT 10 OFFSET 10`처럼 페이지로 나누어 읽는 경우다.

- 가격이 같은 상품이 여러 개면, MySQL은 그 행들을 어떤 순서로든 돌려줄 수 있음
- 그래서 1페이지에 나온 상품이 2페이지에 또 나오거나, 어느 페이지에도 나오지 않는 상품이 생김
- `ORDER BY price DESC, product_id DESC`처럼 기본키를 정렬 기준 끝에 더하면 순서가 하나로 정해짐

### 코드에서 값 넣기: 문자열을 이어 붙이지 않고 자리표시자를 쓴다

- 사용자가 입력한 값을 `"... WHERE name = '" + name + "'"`처럼 이어 붙이면, 입력에 따옴표와 SQL을 섞어 넣어 다른 문장을 실행시킬 수 있음 (SQL 인젝션)
- 값이 들어갈 자리에 `?`를 두고 값은 따로 넘김: `WHERE name = ?`
- Java에서는 `PreparedStatement`가 이 방식이고, Spring의 `JdbcTemplate`이나 JPA도 내부에서 같은 방식을 씀

쿼리문을 묶어서 정리하자면, 테이블은 `CREATE TABLE`로 만들고, 행은 `INSERT`로 넣고 `SELECT`로 읽으며 `UPDATE`와 `DELETE`로 고치고 지우는데, 어느 행에 적용할지는 모두 `WHERE`가 정한다.

운영 중인 테이블에 직접 쿼리를 실행해야 할 때는, 먼저 같은 조건의 `SELECT`로 대상 행을 확인하고 트랜잭션을 연 다음 실행해서, 잘못 걸린 조건이 확정되기 전에 되돌릴 수 있게 해 둔다. 문장을 쓸 때마다 "이 문장은 몇 행에 닿는가"를 먼저 세어 보는 것으로 충분하다.
