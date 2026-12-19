# DispatcherServlet의 개념과 동작 과정

`DispatcherServlet`은 Spring MVC로 들어오는 모든 HTTP 요청을 가장 먼저 받아서, 맞는 컨트롤러 메서드를 찾아 넘겨주는 서블릿이다.
컨트롤러를 찾는 일도, 인자를 채우는 일도, 예외를 응답으로 바꾸는 일도 이 클래스의 `doDispatch()` 메서드 하나가 정한 순서대로 일어난다.
이 글은 그 메서드를 따라가며 어떤 순서로 누구에게 일을 맡기는지, 왜 그렇게 나눠 놓았는지를 정리한다.

### DispatcherServlet은 서블릿이다: 톰캣에 등록되는 것은 이것 하나

이름 그대로 `DispatcherServlet`은 [서블릿](../../../Server/web-server/servlet.md)이다. 톰캣이 아는 것은 서블릿뿐이고, 컨트롤러는 톰캣이 모르는 Spring의 객체다.

- 상속: `HttpServlet` → `FrameworkServlet` → `DispatcherServlet`
- Spring Boot는 이 서블릿 하나를 `/`에 등록함. 그래서 어떤 주소로 오든 톰캣은 이 서블릿을 부름
- 톰캣이 `service()`를 부르면 `doGet()`이든 `doPost()`든 모두 `doDispatch()` 한곳으로 모임
- 내가 만든 컨트롤러는 서블릿이 아님. `DispatcherServlet`이 찾아서 불러 주는 평범한 객체

이렇게 입구를 하나로 모으는 구조가 프론트 컨트롤러 패턴이다. 주소마다 서블릿을 만들던 때에는 인코딩, 인증, 예외 처리가 서블릿마다 되풀이됐는데, 입구가 하나면 그 일을 한 번만 짜면 된다.
[Spring MVC 구조](spring-mvc.md)에서 본 부품들이 모두 이 입구 뒤에 매달려 있다.

### 동작 과정: doDispatch()의 여섯 단계

`GET /api/orders/42`가 들어왔을 때 `doDispatch()`가 하는 일을 순서대로 그리면 이렇다.

![GET /api/orders/42 요청을 DispatcherServlet의 doDispatch가 여섯 단계로 처리하는 순서](images/dispatcher-servlet-dispatch.svg)

실제 코드도 그림과 거의 같은 모양이다. 뼈대만 간추리면 아래와 같다.

```java
try {
    mappedHandler = getHandler(request);                       // ① 핸들러 찾기
    if (!mappedHandler.applyPreHandle(request, response)) {    // ② 인터셉터 preHandle
        return;
    }
    HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
    mv = ha.handle(request, response, mappedHandler.getHandler());   // ③ 핸들러 실행
    mappedHandler.applyPostHandle(request, response, mv);      // ④ 인터셉터 postHandle
} catch (Exception ex) {
    dispatchException = ex;                                    // 던지지 않고 담아 둔다
}
processDispatchResult(request, response, mappedHandler, mv, dispatchException);   // ⑤ 예외 처리, 뷰 렌더링
// ⑥ 끝나면 인터셉터 afterCompletion
```

- **①~④가 하나의 `try` 안에 있음**: 컨트롤러뿐 아니라 핸들러를 찾다가 난 예외, 인터셉터에서 난 예외도 같은 자리에서 잡힘
- **예외는 바로 던지지 않고 ⑤로 넘김**: 그래서 예외를 응답으로 바꾸는 일이 한곳에서 일어남
- **예외가 나면 ④는 건너뜀**: `postHandle`은 컨트롤러가 정상으로 끝났을 때만 불림. 뒷정리는 늘 불리는 `afterCompletion`에 둬야 함
- **`@RestController`의 응답은 ③에서 이미 쓰임**: ⑤의 뷰 렌더링은 뷰 이름을 돌려준 경우에만 일어남

`DispatcherServlet`은 이 순서만 쥐고 있고, 단계마다 하는 일은 인터페이스 뒤의 부품에게 맡긴다. 아래에서 단계를 하나씩 들여다본다.

### HandlerMapping: 서버가 뜰 때 만든 표에서 HandlerMethod를 찾는다

핸들러는 요청을 처리할 대상을 가리키는 말이다. 대부분은 컨트롤러의 메서드다.

- **기동할 때**: `RequestMappingHandlerMapping`이 `@Controller` 빈을 모두 훑어 `@GetMapping` 같은 애너테이션을 읽고, "요청 조건 → 메서드" 표를 만들어 둠
- **요청이 오면**: 주소와 HTTP 메서드로 표에서 찾음. 요청마다 애너테이션을 다시 읽지 않음
- **돌려주는 것**: `HandlerMethod`(컨트롤러 빈과 메서드 정보)에 이 요청에 적용할 인터셉터 목록을 묶은 `HandlerExecutionChain`
- **여러 개가 있음**: `HandlerMapping`은 순서대로 물어보고, 먼저 답한 것을 씀. 정적 파일을 맡는 매핑은 맨 뒤에 있음

인터셉터가 여기서 함께 묶여 나오기 때문에 ②와 ④, ⑥에서 `DispatcherServlet`은 이 묶음에게 "앞 처리 해라", "뒤 처리 해라"만 시키면 된다.

### HandlerAdapter: 핸들러를 직접 부르지 않고 어댑터를 거치는 이유

찾은 핸들러를 바로 부르면 될 것 같은데, `DispatcherServlet`은 그러지 않는다. 핸들러의 생김새가 한 가지가 아니기 때문이다.

| 핸들러의 꼴 | 부르는 어댑터 |
|---|---|
| `@RequestMapping`이 붙은 메서드 | `RequestMappingHandlerAdapter` |
| `HttpRequestHandler` 구현체. 정적 파일을 내보내는 처리기가 이 꼴 | `HttpRequestHandlerAdapter` |
| `Controller` 인터페이스 구현체. 애너테이션 이전의 방식 | `SimpleControllerHandlerAdapter` |
| 함수형으로 등록한 `HandlerFunction` | `HandlerFunctionAdapter` |

`DispatcherServlet`은 "이 핸들러를 다룰 줄 아는가"를 어댑터에게 차례로 묻고, 그렇다고 답한 어댑터에게 `handle()`을 시킨다.
덕분에 새로운 꼴의 핸들러가 생겨도 `DispatcherServlet`의 코드는 그대로다. 디자인 패턴의 어댑터 패턴이 쓰인 자리다.

우리가 쓰는 애너테이션 컨트롤러는 `RequestMappingHandlerAdapter`가 맡고, 그 안에서 세 가지 일이 일어난다.

- **인자 만들기**: 메서드의 매개변수마다 `ArgumentResolver`가 값을 채움. `@PathVariable long id`에는 주소의 `42`를 숫자로 바꿔 넣고, `@RequestBody`에는 본문의 JSON을 객체로 바꿔 넣음
- **메서드 호출**: 리플렉션으로 컨트롤러 메서드를 부름. 리플렉션은 클래스와 메서드 이름을 실행 중에 알아내 호출하는 자바 기능
- **반환값 처리**: `ReturnValueHandler`가 반환값을 응답으로 만듦. 객체라면 `HttpMessageConverter`로 JSON을 써 넣고, 문자열이라면 뷰 이름으로 넘김

컨트롤러 메서드의 매개변수를 그렇게 자유롭게 적을 수 있는 것은 이 어댑터가 메서드의 생김새를 읽고 맞춰서 불러 주기 때문이다.

### 예외 처리: HandlerExceptionResolver를 차례로 거쳐 응답으로 바뀐다

⑤에 예외가 넘어오면 `DispatcherServlet`은 등록된 `HandlerExceptionResolver`에게 순서대로 맡긴다.

| 순서 | 리졸버 | 처리하는 예외 |
|---|---|---|
| 1 | `ExceptionHandlerExceptionResolver` | `@ExceptionHandler` 메서드가 받겠다고 한 예외 |
| 2 | `ResponseStatusExceptionResolver` | `@ResponseStatus`가 붙은 예외, `ResponseStatusException` |
| 3 | `DefaultHandlerExceptionResolver` | Spring MVC가 던지는 예외. 405, 415, 400 같은 상태 코드로 바꿈 |

- 앞의 리졸버가 처리하면 뒤는 묻지 않음
- 셋 다 처리하지 못하면 예외는 `DispatcherServlet` 밖으로 나가 톰캣에 닿음
- 톰캣은 오류 페이지 주소인 `/error`로 요청을 다시 보냄. 이 요청도 `DispatcherServlet`으로 들어와서 Spring Boot의 기본 오류 컨트롤러가 500 응답을 만듦

눈여겨볼 것은 범위다. 이 체인이 받는 것은 `doDispatch()` 안에서 난 예외뿐이라, 그보다 앞에 있는 필터에서 난 예외는 여기에 오지 않는다.

### 정적 파일과 404: 모든 요청을 받는 `/` 매핑의 대가

`/`에 매핑한다는 것은 컨트롤러가 없는 주소까지 전부 받는다는 뜻이다. `/css/app.css` 같은 [정적 파일](../../../Server/web-server/web-server-vs-was.md) 요청도 `DispatcherServlet`으로 들어온다.
원래 그런 파일은 톰캣의 기본 서블릿이 내보내는데, `/` 매핑이 그 자리를 덮어 버렸으니 누군가 대신 처리해 줘야 한다.

| 방법 | 얻는 것 | 내주는 것 |
|---|---|---|
| 주소를 나눔. `/app/*`만 `DispatcherServlet`에 | 정적 파일은 톰캣이 그대로 처리 | 모든 API 주소에 `/app`이 붙음 |
| 전부 받고, 컨트롤러가 없으면 정적 파일에서 찾음 | 주소가 깔끔함 | 없는 주소도 정적 파일 처리기까지 내려감 |

Spring Boot는 둘째 방법을 쓴다. `/**`를 맡는 정적 파일 처리기를 가장 낮은 우선순위로 등록해 둔다.

- 컨트롤러가 있는 주소: `RequestMappingHandlerMapping`이 먼저 답함
- 컨트롤러가 없는 주소: 정적 파일 처리기가 받아 `static` 폴더에서 찾음
- 파일도 없으면: `NoResourceFoundException`을 던지고, 위의 리졸버가 404로 바꿈

그러니 API 서버에서 없는 주소를 불렀을 때의 404는 "컨트롤러를 못 찾았다"가 아니라 "그 이름의 정적 파일이 없다"로 끝난 것이다.

<br>

## 실무 적용을 생각해보면...

-> 가령 오류 응답을 하나의 JSON 형식으로 맞추려고 `@RestControllerAdvice`에 `@ExceptionHandler(Exception.class)`를 두었다고 하자.
그 뒤로 없는 주소를 부르면 404가 아니라 500이 내려간다. 없는 주소에서 난 `NoResourceFoundException`도 리졸버 체인을 지나는데, 첫 번째 리졸버가 "모든 예외"를 받는 내 메서드를 먼저 찾아 버렸기 때문이다.
이런 문제는 **요청이 `doDispatch()`의 어느 단계에서 끝났고, 그 단계의 결과를 누가 받아 갔는지**를 알면 바로 풀린다.

### 404와 405: 컨트롤러에 닿기 전에 난 예외도 내 예외 처리기를 지난다

- 없는 주소, 틀린 HTTP 메서드, 깨진 JSON은 모두 컨트롤러가 불리기 전에 Spring MVC가 던지는 예외
- 원래는 세 번째 리졸버가 404, 405, 400으로 바꿔 줌
- 그런데 `Exception`을 통째로 받는 `@ExceptionHandler`가 있으면 첫 번째 리졸버가 가로채서 전부 500이 됨
- 예외 처리 클래스가 `ResponseEntityExceptionHandler`를 상속하게 하면, Spring MVC의 예외는 제 상태 코드로 나가고 나머지만 내 메서드로 옴
- 오류 본문의 모양을 맞추고 싶으면 그 클래스의 `handleExceptionInternal()`을 재정의

### 배포 직후 첫 요청: DispatcherServlet은 첫 요청에서 초기화된다

- Spring Boot에서 `DispatcherServlet`의 `load-on-startup` 기본값은 `-1`. 서버가 뜰 때가 아니라 첫 요청이 올 때 초기화한다는 뜻
- 초기화 때 `HandlerMapping`, `HandlerAdapter` 같은 부품을 컨테이너에서 모아 옴
- 그래서 첫 요청의 로그에 `Initializing Spring DispatcherServlet 'dispatcherServlet'`과 걸린 시간이 찍힘
- 첫 요청이 이 비용을 내지 않게 하려면 `spring.mvc.servlet.load-on-startup=1`로 기동 시점에 초기화
- 설정을 바꾸지 않았다면, 사용자 요청보다 먼저 들어온 헬스 체크 요청이 이 초기화를 대신 치르게 됨

### 요청이 어느 핸들러로 갔는지: 추측하지 않고 로그로 확인한다

- `logging.level.web=debug`를 주면 요청마다 `DispatcherServlet`의 로그가 남음
- 받은 요청, `Mapped to`와 함께 고른 핸들러, 마지막에 `Completed 200 OK` 같은 결과가 차례로 찍힘
- `Mapped to`에 내 컨트롤러가 아니라 `ResourceHttpRequestHandler`가 찍혔다면, 주소가 틀려서 정적 파일 처리기로 넘어간 것
- 같은 주소와 메서드를 두 컨트롤러에 걸면 요청 때가 아니라 서버가 뜰 때 실패함. 표를 만드는 단계에서 겹침을 알아채기 때문

역할로 정리하자면, `DispatcherServlet`은 직접 일하는 클래스가 아니라 "핸들러 찾기, 인터셉터, 실행, 예외 처리, 마무리"의 순서를 쥐고 단계마다 맞는 부품을 불러 주는 진행자다.

API가 내가 정하지 않은 모양의 오류를 돌려주거나 기대와 다른 상태 코드를 낸다면, 그 요청이 여섯 단계 가운데 어디서 멈췄는지를 디버그 로그로 먼저 가리고, 그 단계의 부품인 매핑이나 예외 리졸버의 설정을 고쳐서 원하는 응답이 나가게 하면 된다. 컨트롤러 메서드 안만 들여다보지 말고 "이 메서드가 불리기 전과 끝난 뒤에 누가 무엇을 했는가"를 함께 떠올리면 원인이 훨씬 빨리 보인다.
