# Spring MVC 구조

Spring MVC는 웹 요청을 처리하는 코드를 Model, View, Controller 세 역할로 나눠 짜도록 틀을 잡아 주는 프레임워크다.
`@GetMapping`을 붙인 메서드 하나만 써도 API가 되는 것은, 그 메서드를 찾아 부르고 결과를 응답으로 바꾸는 부품들이 이미 짜여 있기 때문이다.
MVC가 무엇을 나누자는 것인지, Spring MVC가 그것을 어떤 부품으로 구성했는지, 그 안에서 내가 짜는 코드는 어디에 놓이는지를 정리한다.

### MVC 패턴: Model, View, Controller 세 역할

MVC는 화면이 있는 프로그램의 코드를 세 가지 역할로 나누는 설계 방식이다.

| 역할 | 맡는 일 | 주문 조회라면 |
|---|---|---|
| Controller | 요청을 받아 무엇을 할지 정하고, 결과를 넘겨줌 | `/orders/42` 요청을 받아 주문 조회를 시킴 |
| Model | 업무 규칙과 데이터 | 주문을 찾고, 금액을 계산하고, 그 결과를 담음 |
| View | 결과를 보여 줄 모양 | 주문 정보를 HTML 화면으로 그림 |

- Controller는 직접 계산하지 않고, 직접 그리지도 않음. 둘 사이를 이어 주는 자리
- Model은 화면이 HTML인지 JSON인지 모름
- View는 받은 값을 보여 주기만 함. DB를 조회하거나 규칙을 판단하지 않음

### 나누지 않으면: 한 파일에 섞인 HTTP, 업무 규칙, 화면

나누기 전의 코드가 어떤 모습인지 보면 왜 나누는지가 보인다. 서블릿 하나가 전부 하는 코드다.

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
    long id = Long.parseLong(request.getParameter("id"));          // HTTP에서 값 꺼내기
    Order order = orderDao.findById(id);                           // 데이터 조회
    int total = order.getPrice() * order.getQuantity();            // 업무 규칙
    response.getWriter().write("<h1>주문 " + id + "</h1><p>" + total + "원</p>");  // 화면
}
```

- 화면의 글자 하나를 고치려 해도 업무 규칙이 든 파일을 열어야 함
- 같은 주문 금액 계산이 앱용 API에도 필요하면 그대로 복사하게 됨
- 금액 계산만 테스트하고 싶어도 HTTP 요청 객체를 만들어야 함

역할을 나누면 바뀌는 이유가 다른 코드가 서로 다른 파일에 놓인다. 화면을 고칠 때는 View만, 규칙이 바뀔 때는 Model만 열면 된다.

### Spring MVC의 구조: DispatcherServlet과 일을 나눠 맡는 부품

Spring MVC는 이 세 역할 앞에 **모든 요청을 먼저 받는 서블릿 하나**를 세웠다. `DispatcherServlet`이다. 이렇게 입구를 하나로 모으는 구조를 프론트 컨트롤러 패턴이라고 한다.
[서블릿을 주소마다 하나씩 만들던 방식](../../../Server/web-server/servlet.md)에서는 인증, 값 변환, 예외 처리가 서블릿마다 되풀이됐는데, 입구가 하나가 되면서 그런 공통된 일을 한곳에서 하게 됐다.

![DispatcherServlet이 HandlerMapping과 HandlerAdapter로 컨트롤러를 찾아 부르고, 반환값에 따라 뷰 또는 JSON으로 응답을 만드는 구조](images/spring-mvc-structure.svg)

`DispatcherServlet`은 일을 직접 하지 않고, 정해진 질문을 부품에게 차례로 묻는다.

| 부품 | 답하는 질문 |
|---|---|
| `HandlerMapping` | 이 요청은 어느 컨트롤러 메서드가 맡는가 |
| `HandlerAdapter` | 그 메서드를 어떻게 부르는가. 매개변수를 채우고 반환값을 처리함 |
| `ViewResolver` | 컨트롤러가 돌려준 뷰 이름은 어느 템플릿인가 |
| `HttpMessageConverter` | 본문의 JSON을 객체로, 객체를 JSON으로 어떻게 바꾸는가 |
| `HandlerExceptionResolver` | 처리하다 난 예외를 어떤 응답으로 바꾸는가 |

- 부품은 모두 인터페이스. 구현을 바꾸거나 더할 수 있음
- 예를 들어 `@GetMapping`을 읽어 메서드를 찾는 것은 `HandlerMapping`의 구현 가운데 하나가 하는 일
- 요청이 이 부품들을 지나는 순서는 [요청 하나가 서버 안에서 처리되는 흐름](../../../Server/web-server/request-lifecycle.md)에 정리해 둠

### 응답을 만드는 두 길: 뷰 렌더링과 @ResponseBody

컨트롤러가 무엇을 돌려주느냐에 따라 응답이 만들어지는 길이 갈린다.

```java
@Controller
public class OrderPageController {
    @GetMapping("/orders/{id}")
    public String detail(@PathVariable long id, Model model) {
        model.addAttribute("order", orderService.find(id));   // 화면에 넘길 값
        return "orders/detail";                               // 뷰 이름
    }
}

@RestController
public class OrderApiController {
    @GetMapping("/api/orders/{id}")
    public OrderResponse detail(@PathVariable long id) {
        return orderService.find(id);                         // 객체 그대로
    }
}
```

| | `@Controller` | `@RestController` |
|---|---|---|
| 돌려주는 것 | 뷰 이름과 모델 | 객체 |
| 응답을 만드는 부품 | `ViewResolver`가 템플릿을 찾고, 템플릿이 HTML을 그림 | `HttpMessageConverter`가 객체를 JSON으로 바꿈 |
| 응답 | HTML 화면 | JSON |
| 쓰는 곳 | 서버가 화면까지 만드는 서비스 | 화면이 따로 있는 API 서버 |

- `@RestController`는 `@Controller`에 `@ResponseBody`를 더한 것. 반환값을 뷰 이름으로 보지 않고 응답 본문에 그대로 쓰라는 뜻
- Thymeleaf를 쓰면 뷰 이름 `orders/detail`은 `templates/orders/detail.html`이 됨

API 서버에는 템플릿이 없으니 View가 사라진 것처럼 보인다. 그래도 역할은 남아 있다. 돌려준 객체가 화면에 넘길 데이터이고, 그것을 JSON이라는 모양으로 바꾸는 변환기가 View의 자리를 맡는다.

### 내가 짜는 코드와 프레임워크가 하는 일

그림에서 내가 짜는 코드는 Controller와 Model, 그리고 View에 쓰이는 템플릿뿐이다.

- **내가 짜는 것**: 컨트롤러, 서비스와 리포지토리, 화면이 있다면 템플릿
- **프레임워크가 하는 것**: 주소로 메서드 찾기, 매개변수 채우기, JSON 변환, 뷰 찾기, 예외를 응답으로 바꾸기

MVC의 Model은 클래스 하나가 아니라 역할이다. Spring 프로젝트에서는 서비스, 리포지토리, 도메인 객체가 함께 이 역할을 맡는다. 컨트롤러 메서드의 매개변수로 받는 `Model` 객체는 그 결과를 View에 실어 보내는 그릇일 뿐이다.

### Spring Boot의 자동 구성: 설정 없이 바로 동작하는 이유

예전에는 `DispatcherServlet`을 등록하고 위의 부품을 하나씩 설정 파일에 적어야 했다. Spring Boot는 웹 의존성이 있으면 이것을 대신 해 둔다.

- `DispatcherServlet`을 만들어 `/`에 등록
- JSON 변환기를 등록. 그래서 객체를 반환하기만 하면 JSON이 나감
- `static` 폴더의 [정적 파일](../../../Server/web-server/web-server-vs-was.md)을 내보내는 처리기를 등록
- 처리하지 못한 예외를 `/error`로 보내 기본 오류 응답을 만듦

<br>

## 실무 적용을 생각해보면...

-> 주문을 만드는 컨트롤러 메서드 하나에 입력 검증, 할인 계산, DB 저장, 응답 조립이 모두 들어 있는 경우를 떠올려 보자.
동작은 한다. 그런데 관리자 화면에서도 주문을 만들어야 하게 되면 같은 코드를 복사하게 되고, 할인 규칙을 테스트하려면 서버를 띄워 HTTP 요청을 보내야 한다.
MVC 구조를 쓴다는 것은 애너테이션을 붙이는 일이 아니라 **이 코드가 세 역할 가운데 어디에 속하는지를 정해서 그 자리에 두는 일**이다.

### 컨트롤러: HTTP를 아는 코드만 남긴다

- 컨트롤러가 할 일은 셋. 요청에서 값을 꺼내고, 서비스를 부르고, 결과를 응답으로 돌려줌
- 할인 계산이나 재고 확인 같은 업무 규칙은 서비스와 도메인 객체로 옮기기
- 서비스의 메서드는 `HttpServletRequest`나 `ResponseEntity`를 받지도 돌려주지도 않게 하기. 그래야 배치 작업이나 메시지 처리에서도 같은 서비스를 부를 수 있음
- 이렇게 나누면 테스트도 따로 됨. 규칙은 서버 없이 단위 테스트로, 컨트롤러는 `@WebMvcTest`로 웹 계층만 띄워서 확인

### 응답 객체: 엔티티를 그대로 반환하지 않는다

- JPA 엔티티를 컨트롤러에서 바로 반환하면 테이블의 구조가 곧 API의 모양이 됨
- 컬럼 이름을 바꾸면 앱이 깨지고, 비밀번호 같은 내보내면 안 되는 필드가 섞여 나갈 수 있음
- JSON으로 바꾸는 동안 연관된 객체까지 따라가면서 예상하지 못한 쿼리가 나가기도 함
- 응답 전용 객체를 따로 두고, 서비스나 컨트롤러에서 필요한 값만 옮겨 담기

### 공통 처리: 컨트롤러마다 쓰지 않고 구조의 확장 지점에 둔다

같은 코드가 컨트롤러 여러 곳에 보이면, 그 일을 맡으라고 만들어 둔 자리가 있는지부터 찾는다.

| 되풀이되는 코드 | 옮길 자리 |
|---|---|
| 토큰을 확인하고 사용자를 찾는 코드 | 필터나 인터셉터 |
| 로그인한 사용자를 매개변수로 받고 싶을 때 | `HandlerMethodArgumentResolver` |
| 메서드마다 있는 `try-catch`와 오류 응답 조립 | `@RestControllerAdvice` |
| 입력값이 비었는지 확인하는 `if` | `@Valid`와 검증 애너테이션 |

### 설정을 더할 때: 자동 구성을 통째로 끄지 않는다

- 인터셉터나 CORS 설정을 더하려면 `WebMvcConfigurer`를 구현한 설정 클래스를 만듦
- 여기에 `@EnableWebMvc`를 함께 붙이면 Spring Boot의 MVC 자동 구성이 꺼짐
- 그러면 `static` 폴더의 파일이 갑자기 404가 되는 것처럼, 손대지 않은 곳의 동작이 달라짐
- 예전 글의 설정을 옮겨 올 때 딸려 오기 쉬우니, 필요한 설정만 더하고 `@EnableWebMvc`는 빼기

구조를 놓고 정리하자면, Spring MVC는 `DispatcherServlet`이 요청을 한곳에서 받아 컨트롤러를 찾아 부르고, 컨트롤러는 Model에 일을 시킨 뒤 그 결과를 뷰나 JSON으로 내보내도록 역할을 갈라 둔 틀이다.

컨트롤러가 길어지고 같은 코드가 여러 메서드에 되풀이되기 시작했다면, HTTP를 다루는 부분만 컨트롤러에 남기고 업무 규칙은 서비스로, 공통 처리는 필터와 예외 처리기 같은 확장 지점으로 옮겨서 각 부분을 따로 고치고 따로 테스트할 수 있게 만든다. 코드를 한 줄 쓸 때마다 "이것은 요청을 다루는 코드인가, 규칙인가, 보여 주는 모양인가"부터 정하면 된다.
