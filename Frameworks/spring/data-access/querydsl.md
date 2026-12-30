# QueryDSL

QueryDSL은 쿼리를 문자열이 아니라 자바 코드로 쓰게 해 주는 라이브러리다.
컬럼 이름을 틀리면 컴파일이 되지 않고, 조건을 메서드로 조립할 수 있어서 요청마다 조건이 달라지는 검색에 강하다.
숙소 예약을 검색하는 예시 하나로, 쿼리를 쓰는 법과 동적 쿼리가 만들어지는 원리, 그리고 다른 방법 대신 고를 만한 때를 정리한다.

### 문자열로 쓴 JPQL의 문제: 오타와 조건 조합

JPQL은 테이블이 아니라 엔티티를 상대로 쓰는 쿼리 언어다. 문자열로 적다 보니 두 가지가 불편하다.

```java
String jpql = "select r from Reservation r where 1 = 1";
if (status != null)    jpql += " and r.status = :status";
if (guestName != null) jpql += "and r.guestNmae = :guestName";   // 공백도 빠졌고 이름도 틀렸다
```

- **늦게 발견됨**: 자바 컴파일러에게는 그냥 문자열. 이 코드는 `guestName`을 넣고 실행해 봐야 터짐
- **조합이 늘어남**: 조건을 이어 붙이고, 같은 `if`를 파라미터를 채울 때 한 번 더 써야 함

메서드 이름으로 쿼리를 만드는 방식도 사정은 비슷하다. 넣어도 되고 안 넣어도 되는 조건이 셋이면 조합은 여덟 가지라, `findByStatusAndGuestName` 같은 메서드가 그만큼 필요해진다.

### Q 클래스: 엔티티를 보고 컴파일할 때 만들어진다

컴파일러가 쿼리를 검사하려면 엔티티의 필드가 자바 코드로 있어야 한다. 그 역할을 하는 것이 Q 클래스다.

```mermaid
flowchart LR
  A["Reservation<br/>(엔티티)"] -->|컴파일할 때<br/>애너테이션 프로세서| B["QReservation<br/>(Q 클래스)"]
  B --> C["자바로 쓴 쿼리"]
  C -->|QueryDSL| D["JPQL"]
  D -->|Hibernate| E["SQL"]
```

- `@Entity`가 붙은 클래스마다 `querydsl-apt`라는 애너테이션 프로세서가 `Q`로 시작하는 클래스를 만듦
- `Reservation`의 `status` 필드는 `QReservation.reservation.status`가 됨
- 필드 이름을 바꾸고 다시 빌드하면, 옛 이름을 쓰던 쿼리가 모두 컴파일 오류로 드러남

그림의 뒤쪽에서 보이듯 QueryDSL이 SQL을 바로 만드는 것은 아니다. JPQL까지 만들고, SQL로 바꾸는 일은 Hibernate가 한다. 그래서 지연 로딩이나 영속성 컨텍스트 같은 JPA의 동작은 그대로 적용된다.

### 기본 문법: JPAQueryFactory로 조회하기

`JPAQueryFactory`를 빈으로 하나 등록해 두고 가져다 쓴다. 쓰는 순서는 SQL과 거의 같다.

```java
import static com.example.reservation.QReservation.reservation;

List<Reservation> result = queryFactory
        .selectFrom(reservation)
        .where(reservation.status.eq(CONFIRMED),
               reservation.checkIn.goe(LocalDate.of(2027, 1, 1)))
        .orderBy(reservation.checkIn.asc(), reservation.id.asc())
        .limit(20)
        .fetch();
```

- `where()`에 쉼표로 나열한 조건은 `AND`로 묶임
- 비교는 `eq`, `goe`(이상), `loe`(이하), `contains`, `in` 같은 메서드로 씀
- `status`에 문자열을 넣는 식으로 타입이 어긋나면 컴파일되지 않음
- 값은 문자열에 이어 붙지 않고 파라미터로 바인딩됨

결과를 꺼내는 메서드는 셋을 주로 쓴다. `fetch()`는 목록을, `fetchOne()`은 한 건을, `fetchFirst()`는 `limit(1)`을 건 첫 한 건을 준다. `fetchOne()`은 결과가 둘 이상이면 예외를 던지고, 없으면 `null`을 준다.

### 동적 쿼리: null인 조건은 WHERE에서 빠진다

QueryDSL을 고르는 가장 큰 까닭이 이것이다. `where()`는 `null`을 받으면 그 조건을 건너뛴다.
그러니 조건마다 "값이 없으면 `null`을 돌려주는 메서드"를 만들어 나열하면 된다.

```java
public List<Reservation> search(ReservationSearch cond) {
    return queryFactory
            .selectFrom(reservation)
            .where(statusEq(cond.status()),
                   checkInFrom(cond.from()),
                   guestNameEq(cond.guestName()))
            .fetch();
}

private BooleanExpression statusEq(ReservationStatus status) {
    return status == null ? null : reservation.status.eq(status);
}

private BooleanExpression checkInFrom(LocalDate from) {
    return from == null ? null : reservation.checkIn.goe(from);
}

private BooleanExpression guestNameEq(String name) {
    return StringUtils.hasText(name) ? reservation.guestName.eq(name) : null;
}
```

같은 `search()`에 조건이 다른 두 요청이 들어오면 이렇게 갈린다.

![요청 두 개가 같은 조건 메서드 세 개를 지나며, 값이 없는 조건은 null이 되어 WHERE에서 빠지는 과정](images/querydsl-dynamic-where.svg)

`if`로 문자열을 잇던 코드가 사라졌고, 여덟 가지 조합을 메서드 하나가 처리한다.

### BooleanExpression과 BooleanBuilder: 조건을 담는 두 방법

| | `BooleanExpression` | `BooleanBuilder` |
|---|---|---|
| 모양 | 조건 하나를 돌려주는 메서드 | 조건을 쌓아 가는 객체 |
| 바뀌는가 | 불변. `and()`는 새 식을 만듦 | 가변. `and()`가 자신을 바꿈 |
| 좋은 점 | 이름이 붙고, 다른 쿼리에서 다시 씀 | 반복문으로 `OR`를 쌓기 쉬움 |
| 아쉬운 점 | 메서드가 늘어남 | 끝까지 읽어야 어떤 조건인지 앎 |

기본은 앞의 것으로 두고, 조건의 개수가 실행할 때 정해지면 뒤의 것을 쓰면 된다.

`BooleanExpression`을 메서드 체인으로 이을 때는 조심할 곳이 하나 있다. `statusEq(status).and(...)`에서 앞의 메서드가 `null`을 돌려주면 `NullPointerException`이 난다. 괄호 안에 든 `null`은 무시되지만, `null`에 대고 메서드를 부를 수는 없기 때문이다. 쉼표로 나열하면 이 문제가 없다.

### 필요한 컬럼만 DTO로 받기

목록 화면에 몇 개 컬럼만 필요하다면 엔티티 전체를 읽을 이유가 없다. 이때 `select()`에 담을 모양을 적는데, 흔히 견주는 방법이 둘이다.

| 방법 | 틀린 것을 아는 때 | 대가 |
|---|---|---|
| `Projections.constructor(Dto.class, ...)` | 실행할 때 | 인자의 순서와 타입을 사람이 맞춤 |
| DTO 생성자에 `@QueryProjection` | 컴파일할 때 | DTO가 QueryDSL에 의존함 |

이렇게 받은 DTO는 엔티티가 아니라서 영속성 컨텍스트가 관리하지 않는다. 값을 바꿔도 DB에 반영되지 않으니 조회 전용으로 쓴다.

### 언제 쓰나: 메서드 이름, @Query, Specification과 비교

| 방법 | 어울리는 때 | 한계 |
|---|---|---|
| 메서드 이름 (`findByStatus`) | 조건 한두 개가 고정 | 조건이 늘면 이름이 길어지고 조합이 늘어남 |
| `@Query` | 조건이 고정된 조인과 집계 | 문자열. 오타는 애플리케이션을 띄울 때 드러남 |
| `Specification` | 의존성을 더하지 않고 동적 조건 | JPA Criteria 문법이라 읽기 어려움 |
| QueryDSL | 조건 조합이 요청마다 달라지는 검색 | 빌드 설정과 Q 클래스, 외부 라이브러리 의존 |

얻는 것은 컴파일 시점의 검사와 조립하기 쉬운 조건이고, 내주는 것은 빌드 과정이 하나 늘고 라이브러리 하나에 묶이는 것이다.

<br>

## 실무 적용을 생각해보면...

-> 관리자 화면에서 누군가 검색 조건을 모두 비운 채 조회 버튼을 눌렀는데, 서버의 메모리가 치솟고 응답이 돌아오지 않는 경우를 떠올려 보자.
조건 메서드가 전부 `null`을 돌려주니 `WHERE`가 통째로 사라졌고, 예약 테이블 전체를 엔티티로 읽어 들인 것이다.
조건을 자유롭게 뺄 수 있다는 장점이 그대로 위험이 되므로, **어떤 조합이 와도 읽는 양에 끝이 있는지**를 봐야 한다.

### 조건이 모두 빠질 때: 기간과 개수에 상한을 둔다

- 목록 조회에는 항상 `limit()`을 걸고, 요청으로 받은 페이지 크기에도 최댓값 두기
- 기간처럼 범위를 좁히는 조건은 필수로 만들거나 "최근 3개월" 같은 기본값 주기
- 조합마다 다른 SQL이 나가므로 [인덱스](../../../DataBase/index/composite-index.md)도 조합마다 다르게 걸림. 자주 쓰는 조합부터 [EXPLAIN](../../../DataBase/query-tuning/explain.md)으로 확인
- 수정과 삭제에서는 더 위험함. 동적 조건을 그대로 `update()`나 `delete()`에 넘기면 조건이 빠질 때 모든 행이 대상이 됨

### 정렬 값: 요청으로 받은 문자열을 경로로 쓰지 않는다

- `?sort=checkIn`을 받아 `PathBuilder.get(sort)`로 정렬하는 코드는 편하지만, 이 이름은 바인딩되지 않고 JPQL에 그대로 들어감
- 여기에 쿼리 조각을 넣는 공격이 가능해 CVE-2024-49203으로 등록됨
- 받을 수 있는 값을 정해 두고 직접 연결하기

```java
OrderSpecifier<?> order = switch (sort) {
    case "checkIn" -> reservation.checkIn.asc();
    case "price"   -> reservation.price.desc();
    default        -> reservation.id.desc();
};
```

### 페이지 조회: 개수 쿼리를 따로 쓰고, 필요 없으면 보내지 않는다

- `fetchResults()`는 목록과 전체 개수를 함께 주지만 지원 중단됨. `GROUP BY`가 여럿이거나 `HAVING`이 있으면 결과를 모두 읽어 메모리에서 셈
- 목록 쿼리와 개수 쿼리를 나누면, 개수 쪽에서는 정렬과 필요 없는 조인을 뺄 수 있음
- `PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne)`로 묶으면, 첫 페이지가 다 차지 않았거나 마지막 페이지일 때 개수 쿼리를 생략함
- 전체 개수가 필요 없는 "더 보기" 화면이면 개수 쿼리를 없애고, [뒤쪽 페이지가 느려지는 문제](../../../DataBase/index/covering-index.md)까지 함께 보기

### 라이브러리 선택: 원래 저장소와 OpenFeign 포크

- 원래의 `com.querydsl`은 2024년 1월의 5.1.0이 마지막 릴리스. 위의 취약점을 고친 판이 나오지 않음
- OpenFeign이 이어받은 `io.github.openfeign.querydsl`은 릴리스가 계속되고, 5.6.1과 6.10.1에서 이 취약점을 고침
- Spring Boot가 버전을 관리해 주는 것은 `com.querydsl` 쪽. 포크를 쓰면 버전을 직접 적어야 함
- 자바 패키지 이름은 둘 다 `com.querydsl`이라, 두 의존성이 함께 들어오지 않게 하기

QueryDSL을 정리하자면, 엔티티에서 만든 Q 클래스로 쿼리를 자바 코드로 쓰게 해서 오타는 컴파일러가 잡고 조건은 메서드로 조립하게 하는 도구다.

검색 조건의 조합이 요청마다 달라져 메서드와 `if`가 불어나고 있다면, 조건을 `null`을 돌려줄 수 있는 메서드로 나눠 한 쿼리에 모으고, 읽는 개수와 정렬 값에는 한도를 정해서 어떤 조합이 와도 안전하게 끝나도록 만들 수 있다. 다 쓴 쿼리 앞에서 "조건이 하나도 없으면 무엇이 나가는가"를 확인하는 습관이 가장 싼 안전장치다.
