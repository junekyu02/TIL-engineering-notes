# @ExceptionHandler로 예외 처리하기

`@ExceptionHandler`는 컨트롤러를 처리하다 난 예외를 받아서 HTTP 응답으로 바꾸는 메서드에 붙이는 애너테이션이다.
"이 예외가 나면 이 상태 코드와 이 본문으로 답한다"를 예외 타입별로 한곳에 적어 둘 수 있게 해 준다.
컨트롤러 안에서 쓰는 법, `@RestControllerAdvice`로 전체에 적용하는 법, 여러 메서드 가운데 어느 것이 골라지는지를 정리한다.

### @ExceptionHandler가 없을 때: 컨트롤러마다 try-catch를 쓰거나 기본 500이 나간다

주문을 찾지 못하면 서비스가 `OrderNotFoundException`을 던진다고 하자. 아무 처리도 하지 않으면 두 가지 가운데 하나가 된다.

```java
@GetMapping("/api/orders/{id}")
public ResponseEntity<?> detail(@PathVariable long id) {
    try {
        return ResponseEntity.ok(orderService.find(id));
    } catch (OrderNotFoundException e) {                       // 메서드마다 되풀이
        return ResponseEntity.status(404).body(new ErrorBody("ORDER_NOT_FOUND", e.getMessage()));
    }
}
```

- **메서드마다 `try-catch`**: 같은 코드가 컨트롤러 메서드 수만큼 생기고, 하나라도 빠뜨리면 그 API만 응답 모양이 달라짐
- **잡지 않고 둠**: 예외가 톰캣까지 올라가고, Spring Boot의 기본 오류 응답이 500으로 나감. 주문이 없는 것은 클라이언트가 잘못 물은 것인데 서버 오류로 보임

기본 오류 응답의 본문에는 `timestamp`, `status`, `error`, `path`만 들어 있어서, 클라이언트는 무엇이 잘못됐는지 알 수 없다.

### @ExceptionHandler: 예외 타입에 처리 메서드를 연결한다

`try-catch`를 지우고, 예외를 받을 메서드를 따로 만든다.

```java
@RestController
public class OrderController {

    @GetMapping("/api/orders/{id}")
    public OrderResponse detail(@PathVariable long id) {
        return orderService.find(id);                 // 정상 흐름만 남는다
    }

    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorBody> handleNotFound(OrderNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorBody("ORDER_NOT_FOUND", e.getMessage()));
    }
}
```

- **받는 예외**: 애너테이션에 적은 타입과 그 하위 타입. 적지 않으면 매개변수의 타입을 봄
- **매개변수**: 예외 객체 말고도 `HttpServletRequest`, 예외가 난 `HandlerMethod` 등을 받을 수 있음
- **반환값**: 컨트롤러 메서드와 같음. `ResponseEntity`나 객체를 돌려주면 JSON으로 나감
- **적용 범위**: 이 메서드가 선언된 컨트롤러 클래스 안에서 난 예외만

"컨트롤러에서 난 예외"라고 해서 컨트롤러 코드에서 던진 것만 뜻하지는 않는다. 서비스나 리포지토리에서 던졌더라도 아무도 잡지 않아 컨트롤러 메서드 밖으로 나오면 받는다.
예외 타입은 넓게 잡기보다 구체적으로 적는 편이 안전하다. `RuntimeException`처럼 넓은 타입을 적으면 생각하지 못한 예외까지 같은 응답으로 나가 버린다.

### @RestControllerAdvice: 모든 컨트롤러에 적용한다

컨트롤러가 열 개면 같은 `@ExceptionHandler`를 열 번 쓰게 된다. 이 메서드들을 클래스 하나에 모으고 `@RestControllerAdvice`를 붙이면 모든 컨트롤러에 적용된다.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorBody> handleNotFound(OrderNotFoundException e) { ... }   // 404

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorBody> handleBusiness(BusinessException e) { ... }        // 400

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorBody> handleUnexpected(Exception e) { ... }              // 500
}
```

- `@RestControllerAdvice`는 `@ControllerAdvice`에 `@ResponseBody`를 더한 것. 반환값을 뷰 이름이 아니라 응답 본문으로 씀
- `@ControllerAdvice` 안에 `@Component`가 들어 있어서 컴포넌트 스캔으로 빈이 됨
- 적용할 컨트롤러를 좁힐 수도 있음

| 좁히는 기준 | 쓰는 법 |
|---|---|
| 특정 애너테이션이 붙은 컨트롤러 | `@RestControllerAdvice(annotations = RestController.class)` |
| 특정 패키지 아래의 컨트롤러 | `@RestControllerAdvice("com.example.order")` |
| 특정 타입을 상속한 컨트롤러 | `@RestControllerAdvice(assignableTypes = AdminController.class)` |

이 조건은 서버가 뜰 때가 아니라 요청을 처리하는 중에 평가된다. 조건을 여러 개 걸어 둔 클래스를 많이 만들기보다, 전역 처리 클래스 하나를 기본으로 두는 쪽이 단순하다.

### 어느 메서드가 골라지나: 컨트롤러가 먼저, 그 안에서는 가장 가까운 타입

`OrderNotFoundException`이 `BusinessException`을 상속한다면 위의 세 메서드가 모두 이 예외를 받을 수 있다. 그 가운데 하나가 정해진 규칙으로 골라진다.

![서비스에서 던진 OrderNotFoundException이 컨트롤러를 지나 DispatcherServlet에 잡히고, 리졸버가 가장 가까운 타입의 ExceptionHandler 메서드를 골라 404 응답을 만드는 과정](images/exception-handler-resolve.svg)

예외를 실제로 잡는 것은 `DispatcherServlet`이고, 메서드를 찾는 일은 [예외 리졸버](dispatcher-servlet.md) 가운데 첫 번째인 `ExceptionHandlerExceptionResolver`가 맡는다.

1. **예외가 난 컨트롤러 안**의 `@ExceptionHandler`를 먼저 찾음
2. 없으면 **`@ControllerAdvice` 클래스**에서 찾음. 여러 개면 `@Order`가 앞선 클래스부터
3. 한 클래스 안에 맞는 메서드가 여럿이면 **던져진 예외와 상속 단계가 가장 가까운 타입**을 고름
4. 던져진 예외로 맞는 것이 없으면 그 예외의 **원인 예외**로도 찾음

- 3번 덕분에 `Exception`을 받는 메서드를 두어도 더 구체적인 메서드가 있으면 그쪽이 불림
- 2번과 3번은 순서가 있음. 앞선 클래스에 `Exception`을 받는 메서드가 있으면, 뒤 클래스에 더 구체적인 메서드가 있어도 앞 클래스에서 끝남
- 그래서 "나머지 전부"를 받는 메서드는 우선순위가 가장 낮은 클래스 하나에만 두기

### 상태 코드와 본문을 정하는 방법: ResponseEntity, @ResponseStatus, ProblemDetail

| 방법 | 쓰는 모습 | 맞는 경우 |
|---|---|---|
| `ResponseEntity` 반환 | `ResponseEntity.status(404).body(...)` | 상태 코드, 헤더, 본문을 코드로 정하고 싶을 때 |
| 메서드에 `@ResponseStatus` | `@ResponseStatus(HttpStatus.NOT_FOUND)`를 붙이고 본문 객체만 반환 | 상태 코드가 늘 같을 때 |
| `ProblemDetail` 반환 | `ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, "...")` | 오류 형식을 직접 만들지 않고 표준을 따를 때 |

`ProblemDetail`은 HTTP API의 오류 본문을 `type`, `title`, `status`, `detail`로 정해 둔 표준 형식을 담는 클래스다. 응답의 `Content-Type`은 `application/problem+json`이 된다.
직접 만든 형식은 필드를 마음대로 정할 수 있는 대신 문서로 약속해야 하고, 표준 형식은 약속이 이미 있는 대신 필드 이름이 정해져 있다.

### @ExceptionHandler가 받지 못하는 예외

`@ExceptionHandler`는 `DispatcherServlet`이 잡은 예외에만 동작한다. 그 바깥에서 난 예외에는 닿지 않는다.

- **필터에서 난 예외**: `DispatcherServlet`에 들어오기 전이라 받지 못함. Spring Security의 인증 실패가 여기에 해당
- **다른 스레드에서 난 예외**: `@Async` 메서드나 직접 만든 스레드에서 난 예외는 요청을 처리하는 스레드로 돌아오지 않음
- **이미 잡아서 삼킨 예외**: 서비스에서 `catch`하고 다시 던지지 않으면 컨트롤러 밖으로 나오지 않음
- **처리 메서드 자신이 던진 예외**: `@ExceptionHandler` 안에서 또 예외가 나면 처리하지 못한 것으로 보고 기본 오류 응답으로 넘어감

<br>

## 실무 적용을 생각해보면...

-> 예를 들어 앱을 만드는 쪽에서 "오류 응답의 모양이 API마다 달라서 처리 코드가 세 갈래가 됐다"고 알려 왔다고 해 보자.
살펴보면 주문이 없을 때는 직접 만든 JSON이, 입력값이 틀렸을 때는 Spring이 만든 JSON이, 그 밖의 오류에는 기본 500 응답이 나가고 있다. 예외를 응답으로 바꾸는 곳이 여러 군데로 흩어져 있기 때문이다.
이럴 때 할 일은 **어떤 예외가 나든 전역 처리 클래스 하나를 거쳐 같은 모양으로 나가게 하는 것**이다.

### 오류 응답 형식: 코드와 메시지를 한 모양으로 고정한다

- 본문에 사람이 읽는 메시지와 함께 `ORDER_NOT_FOUND` 같은 오류 코드를 넣기. 클라이언트는 문구가 아니라 코드로 분기해야 문구를 고쳐도 깨지지 않음
- 업무 예외의 부모 클래스를 하나 두고, 예외마다 상태 코드와 오류 코드를 갖게 하기. 그러면 예외가 늘어도 처리 메서드는 부모 타입 하나로 충분
- Spring MVC가 던지는 예외까지 같은 모양으로 맞추려면 전역 처리 클래스가 `ResponseEntityExceptionHandler`를 상속하게 하기
- 없는 주소의 404나 틀린 메서드의 405가 "나머지 전부" 메서드에 걸려 500으로 바뀌는 문제도 이것으로 막음

### 예상한 예외와 예상하지 못한 예외: 로그와 내보내는 정보를 나눈다

- **예상한 예외**: 주문 없음, 재고 부족처럼 업무 규칙으로 던진 것. 4xx로 답하고, 로그는 스택 없이 한 줄이면 충분
- **예상하지 못한 예외**: `NullPointerException`, DB 연결 실패 같은 것. 500으로 답하고, 스택 전체를 `ERROR`로 남김
- 500의 본문에 `e.getMessage()`를 그대로 넣지 않기. SQL 문장이나 테이블, 클래스 이름이 밖으로 나갈 수 있음
- 본문에는 고정된 문구와 요청 번호만 넣고, 자세한 내용은 그 번호로 로그에서 찾기
- "나머지 전부" 메서드에서 로그를 빠뜨리면 500이 났다는 흔적이 어디에도 남지 않음

### 입력값 검증 실패: 어느 필드가 왜 틀렸는지를 꺼내서 준다

- `@Valid`를 붙인 `@RequestBody`가 검증에 실패하면 컨트롤러가 불리기 전에 `MethodArgumentNotValidException`이 던져짐
- 이 예외의 `getBindingResult().getFieldErrors()`에 필드 이름과 메시지가 들어 있음
- 처리 메서드에서 이것을 꺼내 `{"field": "quantity", "message": "1 이상이어야 한다"}` 꼴의 목록으로 본문에 넣기
- 그래야 화면이 틀린 입력 칸 옆에 메시지를 바로 보여 줄 수 있음

### 롤백 시점: 처리 메서드가 불릴 때 트랜잭션은 이미 끝나 있다

- 서비스의 `@Transactional`은 예외가 서비스 메서드를 빠져나가는 순간 롤백을 정함. 예외가 컨트롤러를 지나 `@ExceptionHandler`에 닿는 것은 그 뒤
- 그래서 처리 메서드에서 예외를 응답으로 바꿔도 롤백에는 영향이 없음
- 기본으로 롤백되는 것은 `RuntimeException`과 `Error`뿐. 업무 예외를 체크 예외로 만들면 오류 응답은 나가는데 데이터는 커밋될 수 있음
- 업무 예외는 `RuntimeException`을 상속해 만들기

한 문장으로 정리하자면, `@ExceptionHandler`는 컨트롤러 밖으로 나온 예외를 타입별로 받아 응답으로 바꾸는 메서드이고, `@RestControllerAdvice`에 모으면 그 규칙이 모든 컨트롤러에 적용된다.

API의 오류 응답이 상황마다 다른 모양으로 나가고 있다면, 업무 예외의 부모 클래스와 전역 처리 클래스를 하나씩 두고 예상한 예외는 제 상태 코드와 오류 코드로, 나머지는 로그를 남긴 뒤 고정된 500으로 내보내서 클라이언트가 한 가지 형식만 다루게 만들 수 있다. 예외 클래스를 새로 만들 때 "이 예외는 어떤 상태 코드와 어떤 오류 코드로 나가는가"를 같이 정해 두면 흩어질 일이 없다.
