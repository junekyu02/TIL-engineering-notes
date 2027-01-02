# Hibernate와 Spring Data JPA

JPA는 자바 객체를 관계형 DB에 저장하는 방법을 정한 명세이고, Hibernate는 그 명세를 실제로 구현한 라이브러리다.
Spring Data JPA는 그 위에서 리포지토리 코드를 대신 만들어 준다.
음식점 리뷰를 저장하는 `save()` 한 줄이 어떤 층을 거쳐 DB에 닿는지 따라가며, 셋의 역할과 경계를 정리한다.

### 한눈에 보는 여섯 층

![reviewRepository.save() 호출이 Spring Data JPA, JPA, Hibernate, JDBC, MySQL 드라이버를 차례로 지나며 SQL이 되는 과정](images/hibernate-spring-data-jpa-layers.svg)

노란 두 층, JPA와 JDBC는 인터페이스라서 혼자서는 아무 일도 하지 않는다. 바로 아래의 Hibernate와 드라이버가 그 약속대로 동작을 채운다.

`spring-boot-starter-data-jpa` 하나를 넣으면 가운데의 Spring Data JPA, JPA, Hibernate가 함께 들어온다. 그래서 셋이 한 덩어리처럼 보이기 쉽다.

### JDBC: SQL과 객체 사이를 사람이 잇는다

JDBC는 자바에서 DB에 SQL을 보내는 표준 인터페이스다. DB 회사가 자기 DB에 맞는 구현체, 곧 드라이버를 내놓는다. 덕분에 DB가 바뀌어도 자바 쪽의 호출 방법은 같다.

다만 SQL을 쓰고 결과를 객체로 옮기는 일은 남는다.

- 컬럼을 하나 더하면 `INSERT`, `UPDATE`, `SELECT`와 객체로 옮기는 코드를 모두 고쳐야 함
- 객체는 `review.getRestaurant()`로 다른 객체를 따라가지만, 테이블은 외래 키로 조인해야 함
- 상속이나 컬렉션처럼 테이블에 그대로 대응하지 않는 구조가 있음

이 차이를 대신 메워 주는 기술이 ORM이고, 자바의 ORM 표준이 JPA다.

### JPA: 구현이 없는 명세

```java
@Entity
public class Review {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Long restaurantId;
    private int rating;
    private String content;
}
```

- **애너테이션**: `@Entity`, `@Id`처럼 객체와 테이블의 대응을 적는 방법
- **`EntityManager`**: 저장(`persist`), 조회(`find`), 삭제(`remove`)를 맡는 인터페이스
- **JPQL**: 테이블이 아니라 엔티티를 대상으로 쓰는 쿼리 언어

코드에서 이들의 패키지는 `jakarta.persistence`다. `org.hibernate`로 시작하는 것을 가져다 쓰면 그때부터는 Hibernate에만 있는 기능에 기대는 것이다.

### Hibernate: 엔티티를 관리하고 SQL을 만든다

JPA 구현체는 EclipseLink도 있지만 Spring Boot의 기본은 Hibernate다.

- **SQL 생성**: 엔티티의 매핑을 읽어 `INSERT`, `SELECT` 등을 만듦
- **방언**: DB마다 다른 문법을 맞춤. 페이지 조회가 MySQL에서는 `LIMIT`으로 나감
- **영속성 컨텍스트**: 조회하고 저장한 엔티티를 트랜잭션 동안 보관하며, 바뀐 것을 찾아 `UPDATE`를 만듦

마지막 줄 때문에 SQL이 나가는 시점과 내가 메서드를 부른 시점이 다를 수 있다. 영속성 컨텍스트는 분량이 커서 별도의 글에서 다룬다.

### Spring Data JPA: 인터페이스만 쓰면 구현체가 생긴다

`EntityManager`로 충분히 저장하고 조회할 수 있지만, 엔티티마다 비슷한 리포지토리 클래스를 쓰게 된다. Spring Data JPA는 그 반복을 없앤다.

```java
public interface ReviewRepository extends JpaRepository<Review, Long> {
    List<Review> findByRestaurantIdAndRatingGreaterThanEqual(Long restaurantId, int rating);

    @Query("select avg(r.rating) from Review r where r.restaurantId = :id")
    Double averageRating(@Param("id") Long restaurantId);
}
```

- 애플리케이션이 뜰 때 이 인터페이스의 프록시를 만들어 빈으로 등록
- `save()`, `findById()` 같은 기본 메서드는 `SimpleJpaRepository`가 처리. 안에서 `EntityManager`를 부름
- `findBy...`는 메서드 이름을 쪼개 JPQL을 만듦. 엔티티에 없는 필드 이름이면 서버가 뜨지 않음
- `@Query`가 있으면 이름 대신 적어 둔 JPQL을 씀

조건이 요청마다 달라지면 메서드 이름으로는 한계가 온다. 그때는 [QueryDSL](../spring/data-access/querydsl.md)을 함께 쓴다.

### save()가 하는 판단: persist 또는 merge

`save()`는 무조건 `INSERT`하는 메서드가 아니다. 넘겨받은 엔티티가 새것인지를 먼저 본다.

| 판단 | 부르는 메서드 | 나가는 SQL |
|---|---|---|
| 새 엔티티 | `persist()` | `INSERT` |
| 이미 있는 엔티티 | `merge()` | 관리 중이 아니면 `SELECT`로 읽은 뒤, 없으면 `INSERT`, 달라졌으면 `UPDATE` |

새것인지는 `@Version` 필드가 객체 타입으로 있으면 그것이, 없으면 `@Id`가 `null`인지로 정한다. DB가 번호를 매기는 `Review`는 저장 전에 `id`가 `null`이라 `persist()`로 간다.

### 얻는 것과 내주는 것

| 방법 | 얻는 것 | 내주는 것 |
|---|---|---|
| `JdbcTemplate` | 나가는 SQL이 코드에 그대로 보임 | 매핑과 기본 쿼리를 직접 작성 |
| MyBatis | SQL을 직접 다루면서 매핑은 맡김 | 테이블이 바뀌면 SQL을 일일이 수정 |
| JPA + Spring Data JPA | 기본 쿼리를 쓰지 않음, 객체 중심의 코드, DB 교체가 쉬움 | SQL이 숨어 있어 내부 동작을 알아야 함 |

JPA는 한 건씩 불러 상태를 바꾸는 업무에 강하고, 통계처럼 여러 테이블을 묶어 집계하는 쿼리는 SQL로 쓰는 편이 읽기 쉽다. 하나만 골라야 하는 것은 아니다. `JpaTransactionManager`를 쓰면 같은 DB의 `JdbcTemplate` 쿼리도 [한 트랜잭션](../spring/transaction/transactional-internals.md)에 들어간다.

<br>

## 실무 적용을 생각해보면...

-> 외부 서비스에서 리뷰 1만 건을 옮겨 오면서, 그쪽의 번호를 `id`로 직접 넣고 `saveAll()`을 불렀다고 하자.
SQL 로그를 켜니 `INSERT`보다 먼저 `SELECT`가 1만 번 나간다. `id`가 채워져 있어 `save()`가 이미 있는 엔티티로 판단하고 `merge()`를 부른 것이다.
코드 한 줄이 짧다고 일도 적은 것은 아니니, **그 줄이 아래층에서 어떤 SQL 몇 개가 되는지**를 확인해야 한다.

### id를 직접 정하는 엔티티: 새것이라고 알려 준다

- 엔티티가 `Persistable`을 구현하고 `isNew()`에서 직접 답하게 하면 `persist()`로 감
- 새 객체일 때 `true`, `@PostPersist`와 `@PostLoad`에서 `false`로 바꾸는 필드를 두는 방식. DB에 저장되지 않게 `@Transient` 붙이기
- 객체 타입의 `@Version` 필드를 두어도 됨. 저장 전에는 `null`이라 새것으로 판단함

### 대량 저장: IDENTITY는 INSERT를 묶어 보내지 못한다

- JDBC에는 여러 `INSERT`를 모아 보내는 배치 기능이 있고, `spring.jpa.properties.hibernate.jdbc.batch_size`로 켬
- `GenerationType.IDENTITY`에서는 켜도 효과가 없음. 번호를 알려면 `INSERT`를 바로 실행해야 해서 Hibernate가 배치를 끔
- MySQL에서 수만 건을 넣는 작업이라면 `JdbcTemplate.batchUpdate()`로 이 부분만 내려가기

### 테이블 자동 생성: 운영에서는 validate나 none으로 둔다

| `spring.jpa.hibernate.ddl-auto` | 하는 일 |
|---|---|
| `create` | 시작할 때 테이블을 지우고 다시 만듦 |
| `create-drop` | 위와 같고, 종료할 때 지움 |
| `update` | 엔티티에 맞춰 테이블에 없는 것을 더함 |
| `validate` | 엔티티와 테이블이 맞는지 확인만 함 |
| `none` | 아무것도 하지 않음 |

- `create`가 운영 설정에 섞이면 배포하는 순간 데이터가 사라짐
- `update`는 이름을 바꾼 컬럼을 새 컬럼으로 보고 더함. 옛 컬럼과 데이터는 그대로 남음
- 테이블 변경은 Flyway 같은 도구로 SQL 파일을 남겨 적용하고, 애플리케이션은 `validate`로 어긋남만 잡기
- 애플리케이션용 DB 계정에서 `DROP` 권한을 빼 두면 설정 실수도 막을 수 있음

### 나가는 SQL 확인: 로그를 켜고 횟수를 센다

- 개발 환경에서 `logging.level.org.hibernate.SQL=debug`. 바인딩된 값까지 보려면 `org.hibernate.orm.jdbc.bind=trace`
- 값에는 개인 정보가 섞일 수 있으니 운영에서는 `trace`를 켜지 않기
- API 하나에 같은 모양의 `SELECT`가 반복되면 연관 엔티티를 한 건씩 읽고 있는지 확인
- 느린 것이 횟수가 아니라 쿼리 하나라면, 로그의 SQL을 그대로 가져와 [EXPLAIN](../../DataBase/query-tuning/explain.md)으로 보기

층을 따라 정리하자면, JPA가 약속을 정하고, Hibernate가 그 약속대로 SQL을 만들고, Spring Data JPA가 반복되는 리포지토리 코드를 없앤다.

저장이나 조회가 예상보다 느리거나 쿼리가 많이 나가면, 로그로 실제 SQL을 확인한 뒤 어느 층의 판단인지 찾아 `isNew()`, 배치 설정, 직접 쓴 SQL 중 알맞은 곳에서 고쳐 필요한 쿼리만 나가게 한다. 리포지토리 메서드를 하나 쓸 때마다 "이 줄은 SQL 몇 개인가"를 예상하고 로그와 맞춰 보는 것이 층을 익히는 빠른 방법이다.
