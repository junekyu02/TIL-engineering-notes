# 연관관계 매핑과 연관관계의 주인

연관관계 매핑은 엔티티가 다른 엔티티를 가리키는 참조를 테이블의 외래 키에 대응시키는 일이다.
양쪽 엔티티가 서로를 가리킬 때는 둘 중 어느 참조가 외래 키를 관리하는지 정해야 하는데, 그 참조를 연관관계의 주인이라고 한다.
프로젝트와 작업을 예시로, 가장 기본인 다대일 매핑에서 시작해 주인이 왜 필요한지까지 차례로 정리한다.

### 객체는 참조로, 테이블은 외래 키로 관계를 맺는다

작업 하나는 프로젝트 하나에 속하고, 프로젝트 하나에는 작업이 여러 개 있다. 같은 관계인데 객체와 테이블은 표현하는 법이 다르다.

| | 객체 | 테이블 |
|---|---|---|
| 관계를 담는 곳 | 필드에 든 참조 | 외래 키 컬럼 |
| 따라가는 방향 | 참조가 있는 쪽에서만 | 외래 키 하나로 양쪽에서 조인 |
| 양쪽에서 따라가려면 | 참조를 양쪽에 하나씩, 모두 둘 | 그대로 하나 |

`task` 테이블에 `project_id`만 있으면 작업에서 프로젝트를 찾을 수도, 프로젝트에서 작업들을 찾을 수도 있다. 객체는 `Task`에 `project` 필드가 있어도 `Project`에서 작업을 찾지는 못한다. 이 차이 때문에 매핑할 때 정할 것이 셋 생긴다.

- **다중성**: 다대일, 일대다, 일대일, 다대다 가운데 무엇인가
- **방향**: 한쪽만 참조하는가(단방향), 서로 참조하는가(양방향)
- **주인**: 양방향일 때 어느 참조가 외래 키를 관리하는가

### 다대일 단방향: @ManyToOne과 @JoinColumn

외래 키는 언제나 "다" 쪽 테이블에 있다. 그래서 외래 키가 있는 `Task`에 참조를 두는 다대일이 테이블의 모양과 그대로 맞는, 가장 기본이 되는 매핑이다.

```java
@Entity
public class Task {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "project_id")
    private Project project;
}
```

- **`@ManyToOne`**: 여러 `Task`가 하나의 `Project`를 가리킨다는 뜻
- **`@JoinColumn`**: 이 참조를 저장할 외래 키 컬럼의 이름. 생략하면 `필드 이름_상대의 기본 키 컬럼 이름`, 여기서는 `project_id`
- **`fetch`**: `@ManyToOne`은 기본이 즉시 로딩이라 작업을 읽을 때마다 프로젝트도 함께 읽음. `LAZY`로 적어 두면 실제로 쓸 때 읽음

`task.setProject(project)`로 참조를 넣고 저장하면, `project`의 `id`가 `project_id` 컬럼에 들어간다. 참조를 다른 프로젝트로 바꾸면 [변경 감지](dirty-checking.md)가 동작해, 커밋할 때 `project_id`를 바꾸는 `UPDATE`가 나간다.

### 양방향과 연관관계의 주인: mappedBy

여기에 프로젝트에서 작업 목록을 꺼내는 `project.getTasks()`까지 쓰고 싶다면 `Project`에도 참조를 더한다.

```java
@Entity
public class Project {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToMany(mappedBy = "project")
    private List<Task> tasks = new ArrayList<>();
}
```

![Task.project와 Project.tasks 두 참조 가운데 Task.project만 task 테이블의 project_id 컬럼에 저장되는 모습](images/association-mapping-owner.svg)

이제 객체에는 참조가 둘인데 외래 키는 여전히 하나다. `task.project`는 4번 프로젝트를 가리키는데 `project.tasks`에는 그 작업이 없다면, `project_id`에 무엇을 넣어야 할지 정할 수 없다. 그래서 JPA는 둘 중 하나만 보고 외래 키를 쓰기로 했다.

- **주인**: 외래 키 컬럼을 관리하는 참조. 이 값이 DB에 저장됨
- **주인이 아닌 쪽**: `mappedBy`로 주인의 필드 이름을 가리킴. 읽기만 하고, 바꿔도 DB에 쓰지 않음
- **정하는 기준**: 외래 키가 있는 테이블의 엔티티가 주인. 일대다 관계에서는 언제나 다대일 쪽
- `@ManyToOne`에는 `mappedBy` 속성이 아예 없음. 주인이 아닌 쪽이 될 수 없다는 뜻

"주인"이라는 이름 때문에 더 중요한 엔티티로 읽기 쉬운데, 업무에서 무엇이 중심인지와는 관계가 없다. 외래 키 컬럼이 어느 테이블에 있는지만 본다. 테이블은 단방향일 때와 달라진 것이 없다.

### 주인이 아닌 쪽에만 값을 넣으면 외래 키가 비어 저장된다

양방향에서 가장 자주 나오는 실수가 컬렉션에만 넣는 것이다.

```java
Project project = projectRepository.findById(4L).orElseThrow();
Task task = new Task("로그인 화면");

project.getTasks().add(task);     // 주인이 아닌 쪽에만 넣음
taskRepository.save(task);        // INSERT ... project_id = NULL
```

`task.project`가 비어 있으니 `project_id`는 `NULL`로 들어간다. 오류는 나지 않는다.

반대로 주인 쪽에만 넣으면 DB에는 맞게 저장된다. 다만 같은 트랜잭션 안에서는 [1차 캐시의 `Project` 객체가 그대로 돌아오기](persistence-context.md) 때문에, `project.getTasks()`에는 방금 넣은 작업이 보이지 않는다.

그래서 양쪽을 한 번에 맞추는 메서드를 한 곳에 만들어 두고, 그것만 쓴다.

```java
// Task
public void assignTo(Project project) {
    this.project = project;             // 주인: DB에 저장되는 값
    project.getTasks().add(this);       // 반대쪽: 객체 상태를 맞춤
}
```

### 일대다, 일대일, 다대다: 외래 키가 어디에 있는가

나머지 종류도 같은 질문으로 정리된다. 외래 키가 어느 테이블에 있고, 그것을 어느 참조가 관리하는가.

| 종류 | 외래 키의 위치 | 주인 | 알아 둘 점 |
|---|---|---|---|
| 다대일 `@ManyToOne` | "다" 쪽 테이블 | "다" 쪽 참조 | 가장 기본. 대부분의 관계가 이것으로 표현됨 |
| 일대다 단방향 `@OneToMany` | 기본은 별도의 연결 테이블 | "일" 쪽 컬렉션 | 내 테이블에 없는 것을 관리하게 되어 쿼리가 비효율적 |
| 일대일 `@OneToOne` | 둘 중 고른 쪽 | 외래 키를 둔 쪽 | 주인이 아닌 쪽에서는 지연 로딩이 잘 되지 않음 |
| 다대다 `@ManyToMany` | 연결 테이블 | `mappedBy`가 없는 쪽 | 연결 테이블에 다른 컬럼을 둘 수 없음 |

- 일대다 단방향은 `Project`에만 `List<Task>`를 두는 꼴이다. 작업을 하나 빼면 Hibernate가 그 프로젝트의 연결 행을 모두 지우고 남은 것을 다시 넣는다. 같은 관계라면 다대일 양방향으로 바꾸는 쪽이 낫다.
- 일대일의 주인이 아닌 쪽은 상대 테이블을 읽어 봐야 값이 있는지 알 수 있다. 그래서 `LAZY`로 적어도 조회가 나갈 수 있다.

<br>

## 실무 적용을 생각해보면...

-> 프로젝트 상세 API가 `Project` 엔티티를 그대로 JSON으로 돌려주는 상황이라면, 양방향으로 바꾼 날부터 응답이 오류로 바뀔 수 있다.
JSON으로 바꾸는 쪽이 `project.tasks`를 따라 `Task`로 가고, `task.project`를 따라 다시 `Project`로 돌아오기를 되풀이하기 때문이다.
연관관계를 매핑할 때는 **참조를 어느 쪽에 둘지, 그 참조를 누가 따라가게 되는지**까지 함께 봐야 한다.

### 방향: 다대일 단방향으로 시작하고, 양방향은 필요할 때 더한다

- 외래 키가 있는 쪽의 `@ManyToOne`만으로 저장과 조회가 모두 됨
- 프로젝트의 작업 목록은 `taskRepository.findByProjectId(4L)` 같은 조회로도 얻을 수 있음
- `project.getTasks()`로 따라가야 하는 코드가 생기면 그때 `@OneToMany(mappedBy)`를 더하기. 테이블은 바뀌지 않으니 나중에 더해도 됨
- 양방향으로 만들면 맞춰야 할 참조가 둘이 됨. 편의 메서드 하나로만 관계를 바꾸게 하기

### 응답과 로그: 양방향 엔티티를 그대로 내보내면 순환한다

- 엔티티를 JSON으로 바꾸면 양쪽 참조를 오가다 `StackOverflowError`로 끝남
- Lombok의 `@ToString`이나 직접 쓴 `toString()`에 연관 필드가 들어 있어도 로그를 찍는 순간 같은 일이 생김
- 응답은 필요한 값만 담은 DTO로 만들기. 어디까지 따라갈지를 코드가 정하게 됨
- `toString()`에서는 연관 필드를 빼기. 지연 로딩인 필드라면 로그 한 줄 때문에 쿼리가 나가는 것도 막을 수 있음

### 다대다: 연결 테이블을 엔티티로 만든다

- 작업에 라벨을 여러 개 붙이는 관계는 `@ManyToMany`로 바로 매핑할 수 있음. `task_label` 연결 테이블이 생김
- 그런데 "누가 언제 붙였는지" 같은 컬럼이 필요해지면 `@ManyToMany`로는 담을 곳이 없음
- `TaskLabel` 엔티티를 만들어 `Task`와 `Label` 쪽으로 각각 `@ManyToOne`을 두기. 다대다가 다대일 둘로 풀림
- 연결 행을 하나씩 조회하고 지울 수 있어, 나가는 쿼리도 예측하기 쉬워짐

한 줄로 정리하자면, 연관관계의 주인은 외래 키 컬럼이 있는 테이블의 참조이고, JPA는 그 참조의 값만 DB에 쓴다.

연관관계를 저장했는데 외래 키가 `NULL`이거나 바꾼 관계가 반영되지 않는다면, `mappedBy`가 붙지 않은 쪽 필드에 값을 넣었는지부터 확인하고 편의 메서드로 양쪽을 함께 맞춰 객체와 DB가 같은 관계를 갖게 한다. 새 관계를 매핑할 때 "외래 키를 어느 테이블에 둘 것인가"를 먼저 정하면, 주인과 애너테이션은 거기서 따라 나온다.
