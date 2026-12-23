# 조인 연산: INNER JOIN, OUTER JOIN

조인은 **두 테이블의 행을 조건에 맞게 짝지어 하나의 결과로 합치는 연산**이다.
종류가 여럿이지만 갈리는 지점은 하나로, 짝을 찾지 못한 행을 버리느냐 남기느냐다.
이 글에서는 같은 두 테이블에 조인만 바꿔 가며 결과를 비교하고, `ON`과 `WHERE`의 차이와 DBMS가 짝을 찾는 방법까지 정리한다.

### 조인이 필요한 이유와 조인 조건

[정규화](../basics/normalization.md)를 하면 상품과 공급사가 서로 다른 테이블로 나뉜다. 중복은 사라지지만, "상품 이름과 공급사 이름을 함께" 보려면 나눈 것을 다시 이어야 한다.

```sql
SELECT p.name, s.company
FROM product p
INNER JOIN supplier s ON p.supplier_id = s.supplier_id;
```

- `ON` 뒤가 조인 조건. 이 식이 참인 두 행이 짝이 됨
- 보통은 [외래키와 기본키](../basics/key.md)를 비교하지만, 외래키 제약이 없어도 조건만 적으면 조인할 수 있음
- **등가 조인**: `=`로 값이 같은 행을 찾음. 대부분의 조인이 여기에 해당
- **비등가 조인**: `BETWEEN`, `>=` 같은 비교로 짝을 찾음 (예: `ON p.price BETWEEN g.min_price AND g.max_price`로 가격대 등급 붙이기)

### INNER, LEFT, RIGHT, FULL 조인의 결과 비교

웹캠은 공급사가 아직 정해지지 않았고, C물산은 납품하는 상품이 없다. 이 두 행이 조인마다 다르게 다뤄진다.

![product와 supplier 테이블, 그리고 INNER, LEFT, RIGHT, FULL OUTER JOIN의 결과 행](images/join-result-rows.svg)

짝이 있는 파란 행은 네 결과에 모두 들어 있다. 달라지는 것은 노란 행과 초록 행을 남기는지뿐이다.

| 조인 | 남기는 행 | 웹캠 | C물산 |
|---|---|---|---|
| `INNER JOIN` | 짝이 있는 행만 | 빠짐 | 빠짐 |
| `LEFT JOIN` | 왼쪽 테이블은 전부 | 남음 | 빠짐 |
| `RIGHT JOIN` | 오른쪽 테이블은 전부 | 빠짐 | 남음 |
| `FULL OUTER JOIN` | 양쪽 모두 전부 | 남음 | 남음 |

### INNER JOIN: 짝이 있는 행만 남긴다

- `INNER`는 생략할 수 있어서 `JOIN`이라고만 적으면 INNER JOIN
- 웹캠은 `supplier_id`가 NULL이라 빠짐. NULL은 어떤 값과 `=`로 비교해도 참이 되지 않음
- 짝이 여럿이면 짝의 수만큼 행이 나옴. A상사는 상품이 둘이라 결과에 두 번 등장

### OUTER JOIN: 짝이 없는 행을 NULL로 채워 남긴다

- `LEFT`, `RIGHT`는 `JOIN`을 기준으로 어느 쪽 테이블을 전부 남길지를 가리킴
- 짝이 없으면 상대 테이블의 컬럼을 모두 NULL로 채움
- `OUTER`도 생략할 수 있어서 `LEFT JOIN`과 `LEFT OUTER JOIN`은 같은 뜻
- `RIGHT JOIN`은 테이블 순서를 바꾼 `LEFT JOIN`과 같은 행을 내므로, 한 방향으로 통일하면 쿼리를 읽기 쉬움

MySQL에는 `FULL OUTER JOIN` 문법이 없다. 필요하면 왼쪽 기준의 결과에 오른쪽에만 있는 행을 이어 붙인다.

```sql
SELECT p.name, s.company
FROM product p LEFT JOIN supplier s ON p.supplier_id = s.supplier_id
UNION ALL
SELECT p.name, s.company
FROM product p RIGHT JOIN supplier s ON p.supplier_id = s.supplier_id
WHERE p.product_id IS NULL;
```

둘째 쿼리의 `IS NULL`은 "짝이 없는 행만" 고르는 조건이다. `LEFT JOIN`에 붙이면 공급사가 연결되지 않은 상품처럼 **한쪽에만 있는 데이터**를 찾을 때도 쓸 수 있다.

### ON과 WHERE의 차이: 조인할 때 거르는가, 조인한 뒤에 거르는가

A상사라는 조건을 어디에 적느냐에 따라 `LEFT JOIN`의 결과가 달라진다.

```sql
-- (1) ON에 적은 경우
SELECT p.name, s.company
FROM product p
LEFT JOIN supplier s ON p.supplier_id = s.supplier_id AND s.company = 'A상사';

-- (2) WHERE에 적은 경우
SELECT p.name, s.company
FROM product p
LEFT JOIN supplier s ON p.supplier_id = s.supplier_id
WHERE s.company = 'A상사';
```

| 상품 | (1) ON | (2) WHERE |
|---|---|---|
| 키보드, 마우스 | A상사 | A상사 |
| 모니터, 웹캠 | NULL로 남음 | 결과에서 빠짐 |

- `ON`은 짝을 정하는 조건. 맞는 짝이 없어도 왼쪽 행은 NULL을 달고 남음
- `WHERE`는 [조인이 끝난 결과](sql-execution-order.md)를 거르는 조건. NULL이 채워진 행은 `s.company = 'A상사'`가 참이 아니라서 빠짐

결국 (2)는 `LEFT JOIN`이라고 적었지만 INNER JOIN과 같은 결과를 낸다. MySQL의 옵티마이저도 이런 쿼리는 INNER JOIN으로 바꿔서 실행한다.
INNER JOIN에서는 조건을 어느 쪽에 적어도 결과가 같다. 그래도 짝을 정하는 조건은 `ON`, 결과를 거르는 조건은 `WHERE`에 나눠 적어야 의도가 보인다.

### CROSS JOIN, USING, NATURAL JOIN

- **CROSS JOIN**: 조건 없이 가능한 모든 짝을 만듦. 상품 4행과 공급사 3행이면 12행
- **USING**: 두 테이블의 컬럼 이름이 같을 때 `ON`을 줄여 적는 방법. `USING (supplier_id)`
- **NATURAL JOIN**: 이름이 같은 컬럼을 모두 찾아 자동으로 등가 조인

`NATURAL JOIN`은 짧은 대신 조건이 쿼리에 드러나지 않는다. 나중에 두 테이블에 `created_at`처럼 이름이 같은 컬럼이 생기면 그것까지 조인 조건이 되어, 쿼리를 고치지 않았는데 결과가 달라진다.

### DBMS가 짝을 찾는 방법: 중첩 루프 조인과 해시 조인

조인의 종류가 "무엇을 남길지"라면, 조인 알고리즘은 "짝을 어떻게 찾을지"다. 어느 것을 쓸지는 옵티마이저가 고른다.

| | 중첩 루프 조인 | 해시 조인 |
|---|---|---|
| 동작 | 한쪽 테이블의 행마다 다른 쪽에서 짝을 찾음 | 한쪽을 메모리의 해시 테이블로 만들고, 다른 쪽을 읽으며 짝을 찾음 |
| 잘 맞는 경우 | 먼저 읽는 행이 적고, 다른 쪽 조인 컬럼에 인덱스가 있을 때 | 인덱스 없이 많은 행을 등가 조인할 때 |
| 약한 경우 | 인덱스가 없으면 행마다 다른 쪽 전체를 읽음 | 해시 테이블을 만들 메모리가 필요함 |

중첩 루프에서 먼저 읽는 쪽이 100행이면 다른 쪽을 100번 찾는다. 이때 한 번 찾는 비용을 인덱스가 정하기 때문에, 조인 컬럼의 인덱스가 조인 속도를 크게 좌우한다.

<br>

## 실무 적용을 생각해보면...

-> 공급사 이름을 붙인 상품 목록과, 쿠폰 정보를 붙인 주문 금액 합계를 함께 보여 주는 관리자 화면을 그려 보자.
오류는 없는데 새로 등록한 상품이 목록에 보이지 않고, 주문 금액 합계는 실제보다 크게 나온다.
앞의 것은 짝이 없는 행이 버려져서, 뒤의 것은 짝이 여럿이라 행이 늘어나서 생긴다. 둘 다 **조인을 거치며 행의 수가 어떻게 바뀌었는지**를 봐야 찾을 수 있다.

### 사라지는 행: NULL이 들어갈 수 있는 컬럼을 INNER JOIN으로 이었다

- `supplier_id`가 NULL인 상품은 INNER JOIN에서 조용히 빠짐
- 없어도 보여야 하는 정보라면 `LEFT JOIN`으로 잇고, 화면에서는 NULL을 "미정"처럼 처리
- `LEFT JOIN`인데도 빠진다면, 오른쪽 테이블의 조건이 `WHERE`에 있는지 확인
- 반대로 외래키가 `NOT NULL`이라 짝이 늘 있다면 INNER JOIN으로 충분

### 부풀려진 합계: 1:N 관계를 조인한 뒤에 SUM을 했다

주문 하나(50,000원)에 주문 상품이 2개, 사용한 쿠폰이 2장이라고 하면 이렇게 된다.

| 조인 | 행 수 | `SUM(o.amount)` |
|---|---|---|
| 주문만 | 1 | 50,000 |
| 주문 + 주문 상품 | 2 | 100,000 |
| 주문 + 주문 상품 + 쿠폰 | 4 | 200,000 |

- 주문 금액이 짝의 수만큼 복사된 뒤에 더해진 것
- N쪽 테이블을 서브쿼리에서 먼저 `GROUP BY`로 묶어 주문당 한 행으로 만든 다음 조인
- `SUM(DISTINCT o.amount)`는 금액이 같은 다른 주문까지 하나로 합쳐 버려서 해결책이 되지 않음

### 0건 집계: LEFT JOIN 뒤의 COUNT(*)는 0이 아니라 1을 센다

- 공급사별 상품 수를 셀 때, 상품이 없는 C물산도 NULL로 채운 행이 하나 남아 `COUNT(*)`가 1이 됨
- `COUNT(p.product_id)`처럼 오른쪽 테이블의 컬럼을 세면 NULL을 빼고 세어 0이 나옴

### 느린 조인: 조인 컬럼에 인덱스가 있는지 EXPLAIN으로 확인한다

- MySQL의 `EXPLAIN`에서 Extra에 `Using join buffer (hash join)`이 보이면, 그 테이블은 인덱스로 짝을 찾지 않은 것
- MySQL은 외래키 제약을 걸면 참조하는 컬럼에 인덱스가 없을 때 자동으로 만들어 줌
- 외래키 제약 없이 컬럼만 둔 테이블은 인덱스가 저절로 생기지 않으니 직접 추가
- `WHERE`로 먼저 읽을 행을 줄이면 짝을 찾는 횟수도 함께 줄어듦

짧게 정리하자면, 조인은 조건에 맞는 행끼리 짝짓는 연산이고, INNER JOIN은 짝이 없는 행을 버리고 OUTER JOIN은 NULL을 채워 남긴다.

목록에서 데이터가 빠지거나 합계가 맞지 않는다면, 테이블을 하나씩 이을 때마다 행의 수를 세어 어느 조인에서 줄거나 늘었는지 찾고, 조인의 종류를 바꾸거나 N쪽을 먼저 묶어서 기대한 행 수로 되돌린다. 쿼리에 `JOIN`을 하나 더할 때 "이 테이블에는 짝이 없을 수도, 여럿일 수도 있는가"를 물어보면 두 문제를 미리 막을 수 있다.
