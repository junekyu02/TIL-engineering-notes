# 프록시와 지연 로딩

지연 로딩은 연관된 엔티티를 함께 읽지 않고, 실제로 쓰는 순간까지 조회를 미루는 방식이다.
미뤄 둔 동안 그 자리를 채우는 가짜 객체가 프록시다. 겉은 엔티티와 같지만 안은 비어 있고, 메서드를 부르면 그때 DB를 읽는다.
강의와 강사를 예시로 프록시가 어떻게 생겼고 언제 쿼리를 보내는지, 어떤 때 실패하는지를 순서대로 정리한다.

### 즉시 로딩과 지연 로딩: 연관 엔티티를 언제 읽는가

강의 하나를 조회하면 강사, 수강생, 목차처럼 연결된 엔티티가 줄줄이 따라온다. 전부 읽으면 쓰지도 않을 데이터 때문에 조인과 쿼리가 늘어난다. 그래서 어디까지 읽을지를 연관관계마다 정한다.

| | 즉시 로딩 `EAGER` | 지연 로딩 `LAZY` |
|---|---|---|
| 읽는 때 | 엔티티를 조회할 때 함께 | 연관 엔티티를 실제로 쓸 때 |
| 참조에 들어 있는 것 | 실제 엔티티 | 프록시 |
| 기본값인 곳 | `@ManyToOne`, `@OneToOne` | `@OneToMany`, `@ManyToMany` |
| 대가 | 쓰지 않아도 읽음 | 쓸 때마다 쿼리가 한 번씩 더 나갈 수 있음 |

```java
@Entity
public class Lecture {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToOne(fetch = FetchType.LAZY)
    private Instructor instructor;
}
```

[`@ManyToOne`](association-mapping.md)은 적지 않으면 즉시 로딩이다. 위처럼 `LAZY`로 적어야 `instructor` 자리에 프록시가 들어간다.

### 프록시 객체의 구조: 엔티티를 상속하고 실제 객체에 넘긴다

프록시는 Hibernate가 실행 중에 만든 클래스의 객체다. `lecture.getInstructor().getClass()`를 찍어 보면 `Instructor$HibernateProxy$...` 같은 이름이 나온다.

- **상속**: `Instructor`를 상속한 클래스라서 `Instructor` 타입의 필드에 그대로 들어감
- **갖고 있는 것**: 식별자 `id`와, 실제 엔티티를 가리킬 참조 `target`. 처음에는 `target`이 비어 있음
- **하는 일**: 메서드가 불리면 `target`의 같은 메서드를 대신 불러 줌. `target`이 비어 있으면 먼저 채움

상속해서 만들기 때문에 엔티티에 조건이 붙는다. 클래스와 getter가 `final`이면 프록시를 만들 수 없고, 인자 없는 생성자가 있어야 한다.

### 프록시 초기화: 처음 쓰는 순간 SELECT가 나간다

비어 있던 `target`을 DB에서 읽어 채우는 일을 초기화라고 한다.

![강의를 조회할 때는 강의 테이블만 읽고, 강사 프록시의 getName()을 처음 부를 때 영속성 컨텍스트가 강사를 SELECT해 target에 연결하는 순서](images/proxy-lazy-loading-init.svg)

1. 강의를 조회함. `lecture` 테이블만 읽고, `instructor_id`의 값 3으로 프록시를 만들어 둠
2. `lecture.getInstructor()`는 그 프록시를 돌려줌. 쿼리 없음
3. `instructor.getName()`을 부르면 프록시가 [영속성 컨텍스트](persistence-context.md)에 초기화를 요청
4. 영속성 컨텍스트가 `SELECT`로 강사를 읽어 실제 엔티티를 만들고, 프록시의 `target`에 연결
5. 프록시가 `target.getName()`을 불러 결과를 돌려줌

초기화는 한 번만 일어난다. 그 뒤의 호출은 쿼리 없이 `target`으로 넘어간다. 초기화했다고 프록시가 실제 엔티티로 바뀌는 것은 아니고, 프록시를 거쳐 실제 엔티티에 닿게 될 뿐이다.

### 초기화 없이 되는 것: getId()와 getReference()

프록시가 이미 알고 있는 값만 쓰면 DB를 읽지 않는다.

- `lecture.getInstructor().getId()`: 식별자는 프록시가 갖고 있어 쿼리 없음
- `entityManager.getReference(Instructor.class, 3L)`: 조회하지 않고 프록시만 받음. `find()`는 바로 `SELECT`
- 받은 프록시를 다른 엔티티의 연관 필드에 넣어 저장하는 것도 쿼리 없이 됨. 외래 키에 넣을 `id`만 있으면 되기 때문

초기화됐는지는 `Hibernate.isInitialized(instructor)`로 확인하고, 메서드를 부르지 않고 미리 채우려면 `Hibernate.initialize(instructor)`를 쓴다.

### 프록시라서 달라지는 것: 타입 비교와 동일성

프록시는 엔티티인 척하지만 클래스가 다르다. 코드에서 차이가 드러나는 곳은 정해져 있다.

- `instructor.getClass() == Instructor.class`는 `false`. 타입을 확인할 때는 `instanceof`
- `equals()`를 직접 쓴다면 `getClass()` 비교 대신 `instanceof`를, 상대의 필드 대신 getter를 써야 함. 넘어온 객체가 프록시면 필드는 비어 있기 때문
- 한 영속성 컨텍스트에서 같은 `id`는 한 객체로만 돌아옴. 실제 엔티티를 먼저 읽었다면 `getReference()`도 그 엔티티를 주고, 프록시가 먼저 있었다면 `find()`도 그 프록시를 줌

### 컬렉션의 지연 로딩: 컬렉션 래퍼가 프록시 역할을 한다

`@OneToMany`로 매핑한 `List<Chapter> chapters`에는 엔티티 프록시 대신 Hibernate의 컬렉션 객체가 들어간다. `List`면 `PersistentBag`이다.

- `lecture.getChapters()`까지는 쿼리 없음
- `size()`를 부르거나 순회를 시작하면 그 강의의 목차를 한 번에 읽음
- 필드 타입은 `ArrayList`가 아니라 `List` 같은 인터페이스로 선언. Hibernate가 자기 구현체로 바꿔 넣을 수 있어야 함

### LazyInitializationException: 영속성 컨텍스트가 닫힌 뒤의 초기화

초기화는 프록시 혼자 하지 못한다. 자신을 만든 영속성 컨텍스트에 부탁해야 하는데, 그것이 이미 닫혔다면 읽어 올 길이 없다.

```java
Lecture lecture = lectureService.findLecture(12L);   // 트랜잭션이 끝나 준영속
lecture.getInstructor().getName();                   // LazyInitializationException: no Session
```

트랜잭션이 끝난 뒤의 엔티티, `clear()`나 `detach()`로 떼어 낸 엔티티에서 아직 초기화되지 않은 프록시를 건드리면 이 예외가 난다. 이미 초기화된 프록시는 `target`이 있어 문제없이 동작한다.

<br>

## 실무 적용을 생각해보면...

-> 운영 설정에서 `spring.jpa.open-in-view`를 `false`로 바꾼 뒤, 잘 되던 강의 상세 API가 `LazyInitializationException`으로 실패하기 시작했다고 가정해 보자.
그동안은 영속성 컨텍스트가 응답이 나갈 때까지 열려 있어서, 컨트롤러가 응답을 만들며 강사 프록시를 건드려도 그 자리에서 조회가 됐던 것이다.
지연 로딩을 쓰는 코드는 **프록시가 어디에서 초기화되는지, 그때 영속성 컨텍스트가 열려 있는지**를 알고 있어야 한다.

### 트랜잭션 밖의 초기화: 필요한 연관은 서비스 안에서 읽는다

- 서비스가 엔티티를 그대로 돌려주면, 프록시가 언제 초기화될지는 그것을 받아 쓰는 쪽이 정하게 됨
- 응답에 강사 이름이 필요하면 서비스의 트랜잭션 안에서 꺼내 DTO에 담아 돌려주기
- 여러 건을 다룰 때는 하나씩 초기화하지 말고 페치 조인이나 `@EntityGraph`로 처음부터 함께 조회
- `@Async` 메서드나 이벤트 리스너처럼 다른 스레드로 넘길 때는 엔티티 대신 필요한 값이나 `id`를 넘기기

### 로딩 방식의 기본값: 다대일과 일대일에는 LAZY를 적는다

- `@ManyToOne`, `@OneToOne`은 적지 않으면 즉시 로딩. 강의만 필요한 조회에서도 강사를 읽음
- JPQL로 강의 100건을 조회하면, 즉시 로딩인 강사를 채우려고 강사 조회가 뒤따라 나감
- 모든 연관을 `LAZY`로 두고, 함께 필요한 화면에서만 조회 쿼리에 명시해 같이 읽는 편이 쿼리 수를 예측하기 쉬움
- 지연 로딩도 목록에서 하나씩 초기화하면 같은 수의 쿼리가 나감. 이것이 N+1 문제이고, 로딩 방식만 바꿔서는 없어지지 않음

### 외래 키만 필요할 때: 조회하지 않고 참조만 얻는다

- 수강 후기를 저장할 때 필요한 것은 `lecture_id`에 넣을 값 하나인데, `findById()`로 강의를 읽으면 `SELECT`가 한 번 나감
- Spring Data JPA의 `getReferenceById(12L)`는 프록시만 돌려줌. 그것을 후기의 `lecture` 필드에 넣어 저장하면 `INSERT`만 나감
- 12번 강의가 없으면 조회 단계에서 걸러지지 않고, `INSERT`할 때 외래 키 제약 위반으로 실패함
- 존재 여부를 확인해 알맞은 오류 응답을 줘야 하는 API라면 `findById()`로 읽는 쪽이 맞음

끝으로 정리하자면, 지연 로딩은 연관 엔티티 자리에 `id`만 가진 프록시를 넣어 두고, 처음 쓰는 순간 영속성 컨텍스트가 DB에서 읽어 채우게 하는 방식이다.

개발하다가 `LazyInitializationException`을 만나면 설정으로 영속성 컨텍스트를 더 오래 열어 두기보다, 그 데이터가 필요한 서비스 메서드 안에서 함께 조회해 DTO로 내보내 트랜잭션 밖에서는 프록시를 건드릴 일이 없게 한다. 연관 엔티티를 쓰는 코드에서 쿼리가 언제 나가는지는 "이 객체가 아직 초기화되지 않은 프록시인가, 지금 영속성 컨텍스트가 열려 있는가" 두 가지로 설명된다.
