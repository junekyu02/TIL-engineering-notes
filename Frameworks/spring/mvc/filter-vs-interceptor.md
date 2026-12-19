# 서블릿 필터와 인터셉터

필터와 인터셉터는 둘 다 컨트롤러의 앞뒤에 끼어들어 인증, 로그 같은 공통 처리를 하는 장치다.
하는 일은 비슷해 보이지만 필터는 서블릿 표준이 정한 것이고, 인터셉터는 Spring MVC가 만든 것이라 놓이는 자리와 알 수 있는 정보가 다르다.
각각이 어떻게 동작하고 무엇이 다른지, 그래서 어떤 처리를 어디에 두는지를 정리한다.

### 필터와 인터셉터의 자리: DispatcherServlet의 앞과 안

![요청이 서블릿 컨테이너의 필터 두 개를 지나 DispatcherServlet 안의 인터셉터와 컨트롤러에 닿았다가 같은 길로 돌아오는 구조](images/filter-vs-interceptor-layers.svg)

요청은 필터를 차례로 지나 `DispatcherServlet`에 닿고, 그 안에서 인터셉터를 거쳐 컨트롤러에 이른다. 응답은 같은 길을 거꾸로 돌아 나온다.

- **필터**: 톰캣 같은 [서블릿 컨테이너](../../../Server/web-server/servlet.md)가 서블릿을 부르기 전에 실행함. Spring MVC가 없어도 동작
- **인터셉터**: `DispatcherServlet`이 컨트롤러를 부르기 전후에 실행함. [Spring MVC](spring-mvc.md) 안에서만 동작

자리가 다르니 볼 수 있는 것도 달라진다. 필터가 실행될 때는 아직 어느 컨트롤러가 불릴지 정해지지 않았고, 인터셉터가 실행될 때는 이미 정해져 있다.

### 서블릿 필터: chain.doFilter()를 기준으로 앞과 뒤가 나뉜다

필터는 `Filter` 인터페이스의 `doFilter()` 하나로 요청과 응답을 모두 다룬다.

```java
public class TimingFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        long start = System.nanoTime();              // 들어가는 길
        try {
            chain.doFilter(request, response);       // 다음 필터로. 마지막 필터라면 서블릿으로
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;   // 돌아오는 길
            log.info("{} {}ms", ((HttpServletRequest) request).getRequestURI(), ms);
        }
    }
}
```

- **체인**: 필터는 여러 개가 줄지어 있고, `chain.doFilter()`가 다음 차례를 부름
- **중단**: `chain.doFilter()`를 부르지 않고 응답을 직접 쓰면 요청은 거기서 끝남. 서블릿도 컨트롤러도 불리지 않음
- **객체 교체**: 다음으로 넘기는 `request`와 `response`를 다른 객체로 감싸서 넘길 수 있음. 본문을 여러 번 읽게 해 주는 래퍼가 이 방식으로 동작
- **생명주기**: `init()`과 `destroy()`는 서버가 뜨고 내려갈 때 한 번씩만 불림

`chain.doFilter()` 한 줄이 서블릿과 컨트롤러의 실행 전체를 감싸고 있는 셈이라, 그 줄 위에 쓴 코드는 요청 때, 아래에 쓴 코드는 응답 때 실행된다.

### 인터셉터: preHandle, postHandle, afterCompletion

인터셉터는 `HandlerInterceptor` 인터페이스로 만들고, 끼어드는 시점마다 메서드가 따로 있다.

| 메서드 | 불리는 때 | 불리지 않는 경우 |
|---|---|---|
| `preHandle()` | 컨트롤러를 부르기 전 | 앞선 인터셉터가 `false`를 돌려줌 |
| `postHandle()` | 컨트롤러가 정상으로 끝난 뒤, 뷰를 그리기 전 | 컨트롤러에서 예외가 남 |
| `afterCompletion()` | 요청 처리가 모두 끝난 뒤 | 자신의 `preHandle()`이 `true`를 돌려주지 못함 |

필터와 가장 다른 점은 세 번째 매개변수 `handler`다. 이 요청을 처리할 컨트롤러 메서드의 정보가 여기에 담겨 온다.

```java
public class AdminCheckInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (!(handler instanceof HandlerMethod method)) return true;        // 정적 파일 요청 등
        if (!method.hasMethodAnnotation(AdminOnly.class)) return true;      // 표시가 없는 메서드는 통과
        if (isAdmin(request)) return true;
        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        return false;                                                       // 컨트롤러를 부르지 않는다
    }
}
```

- 주소가 아니라 **메서드에 붙은 애너테이션**을 보고 판단할 수 있음. 위 코드의 `@AdminOnly`는 직접 만든 애너테이션
- `true`를 돌려주면 다음으로 진행, `false`면 중단. 요청과 응답 객체를 다른 것으로 바꿔 넘길 수는 없음
- 등록은 `WebMvcConfigurer`의 `addInterceptors()`에서 하고, `addPathPatterns()`와 `excludePathPatterns()`로 적용할 주소를 고름

### 실행 순서: 필터 둘과 인터셉터 둘이 있을 때

필터 A, B와 인터셉터 1, 2를 순서대로 등록했다면 요청 하나에 이렇게 실행된다.

```text
필터 A 앞 → 필터 B 앞
  → 인터셉터 1 preHandle → 인터셉터 2 preHandle
    → 컨트롤러
  → 인터셉터 2 postHandle → 인터셉터 1 postHandle
  → 인터셉터 2 afterCompletion → 인터셉터 1 afterCompletion
필터 B 뒤 → 필터 A 뒤
```

- 들어갈 때는 등록한 순서, 나올 때는 그 반대
- 컨트롤러에서 예외가 나면 `postHandle` 줄만 빠지고 `afterCompletion`은 그대로 불림
- `@RestController`의 응답은 `postHandle`보다 먼저 쓰임. 그래서 `postHandle`에서 헤더를 더해도 이미 늦음

### 필터와 인터셉터의 차이

| | 필터 | 인터셉터 |
|---|---|---|
| 정한 곳 | 서블릿 표준 | Spring MVC |
| 실행하는 주체 | 서블릿 컨테이너 | `DispatcherServlet` |
| 자리 | `DispatcherServlet` 앞 | `DispatcherServlet` 안, 컨트롤러 앞뒤 |
| 걸리는 요청 | 주소 패턴에 맞는 모든 요청. 컨트롤러가 없는 주소도 포함 | 핸들러가 정해진 요청 |
| 아는 것 | 요청과 응답 | 요청과 응답, 그리고 불릴 컨트롤러 메서드 |
| 요청·응답 객체 교체 | 가능 | 불가능 |
| 멈추는 법 | `chain.doFilter()`를 부르지 않음 | `preHandle()`에서 `false` |
| 예외가 나면 | `@ExceptionHandler`가 받지 못함 | `@ExceptionHandler`가 받음 |

- 필터는 Spring이 관리하지 않는다는 말은 절반만 맞음. 실행은 컨테이너가 하지만 필터 객체는 Spring 빈으로 만들 수 있고, 다른 빈도 주입받을 수 있음
- 예외에서 갈리는 이유는 자리에 있음. 예외를 응답으로 바꾸는 일은 `DispatcherServlet`이 하는데, 필터는 그 바깥에 있기 때문

### 어디에 둘까: 필터, 인터셉터, 그리고 AOP

공통 처리를 두는 자리로는 AOP도 있다. AOP는 요청이 아니라 메서드 호출에 끼어드는 Spring의 기능이다.

| 자리 | 어울리는 일 | 이유 |
|---|---|---|
| 필터 | 인코딩, CORS, 요청 번호 붙이기, 본문 감싸기, 인증 | 컨트롤러가 무엇이든 모든 요청에 해야 하고, 되도록 일찍 해야 함 |
| 인터셉터 | 컨트롤러 메서드의 애너테이션에 따른 검사, API별 호출 기록 | 어느 메서드가 불리는지 알아야 함 |
| AOP | 트랜잭션, 서비스 메서드의 실행 시간 측정 | 웹 요청이 아니어도 걸려야 하고, 메서드의 인자와 반환값을 봐야 함 |

컨트롤러의 앞뒤 처리를 AOP로 할 수도 있지만 보통은 인터셉터가 낫다. 컨트롤러는 메서드마다 인자와 반환 타입이 제각각이라 AOP로 묶기 어렵고, 인터셉터는 요청과 응답 객체를 매개변수로 바로 받기 때문이다.

<br>

## 실무 적용을 생각해보면...

-> 요청에 실려 온 토큰을 검사해서 로그인한 사용자만 API를 쓰게 해야 하는 상황이라면, 그 코드를 필터에 둘지 인터셉터에 둘지부터 정해야 한다.
둘 다 동작은 한다. 다만 인터셉터에 두면 적어 둔 주소 패턴이 컨트롤러의 주소 매칭과 어긋날 때 검사가 빠질 수 있고, 필터에 두면 예외가 공통 오류 응답으로 나가지 않는다.
결국 **모든 요청을 일찍 막아야 하는 일인지, 어느 컨트롤러 메서드인지 알아야 하는 일인지**로 자리가 갈린다.

### 인증: 바깥의 필터에서 막고, 메서드별 규칙은 안쪽에서 본다

- Spring 공식 문서는 인터셉터를 보안 계층으로 쓰는 것을 권하지 않음. 인터셉터에 적은 주소 패턴과 컨트롤러의 주소 매칭이 어긋나면 검사가 빠지기 때문
- 그래서 Spring Security는 필터로 동작함. 톰캣에는 `DelegatingFilterProxy`라는 필터 하나만 등록되고, 이것이 Spring 빈인 보안 필터 묶음에 일을 넘김
- 토큰 확인처럼 모든 요청에 해야 하는 인증은 필터 쪽에, "이 메서드는 관리자만" 같은 규칙은 컨트롤러 메서드 가까이에 두기
- 필터에서 던진 예외는 `@RestControllerAdvice`에 닿지 않음. 응답을 직접 쓰는 방법은 [요청 하나가 서버 안에서 처리되는 흐름](../../../Server/web-server/request-lifecycle.md)에 정리해 둠

### 필터를 빈으로 등록할 때: 순서를 정하고, 두 번 실행되지 않게 한다

- Spring Boot는 `Filter` 타입의 빈을 발견하면 톰캣에 자동으로 등록함. 주소 패턴은 `/*`
- 순서는 필터 클래스에 `@Order`를 붙이거나 `FilterRegistrationBean`의 `setOrder()`로 정함. 요청 번호를 붙이는 필터는 인증 필터보다 앞에 와야 인증 실패 로그에도 번호가 남음
- 실제로 등록된 순서는 `logging.level.web=debug`를 주면 서버가 뜰 때 로그로 확인 가능
- `@Component`를 붙인 필터를 Spring Security의 필터 묶음에도 추가하면, 톰캣이 한 번, Security가 한 번 불러서 두 번 실행됨
- 이때는 `FilterRegistrationBean`의 `setEnabled(false)`로 자동 등록을 끄기

### 인터셉터를 짤 때: 뒷정리는 afterCompletion에, handler는 타입부터 확인한다

- `postHandle()`은 예외가 나면 불리지 않음. 시작 시각을 지우거나 `ThreadLocal`을 비우는 뒷정리는 `afterCompletion()`에 두기
- `afterCompletion()`의 예외 인자는 `@ExceptionHandler`가 처리한 예외라면 `null`로 옴. 실패를 기록할 때는 이 인자 대신 응답의 상태 코드를 보기
- 등록한 인터셉터는 정적 파일 요청에도 걸림. 이때 `handler`는 `HandlerMethod`가 아니므로 바로 형 변환하면 `ClassCastException`이 남
- 처리하지 못한 예외로 `/error`에 다시 들어온 요청에도 인터셉터는 한 번 더 걸림. 필요 없으면 `excludePathPatterns("/error")`로 빼기
- 응답 본문이나 헤더를 고치고 싶으면 `postHandle()`이 아니라 `ResponseBodyAdvice`를 쓰기. 응답이 쓰이기 직전에 불림

차이를 한 줄로 정리하자면, 필터는 서블릿 앞에서 요청과 응답 자체를 다루고, 인터셉터는 `DispatcherServlet` 안에서 어느 컨트롤러 메서드가 불릴지 아는 채로 앞뒤 처리를 한다.

공통 처리를 새로 넣어야 할 때는, 컨트롤러와 상관없이 모든 요청에 일찍 걸려야 하면 필터에, 불릴 메서드의 정보가 필요하면 인터셉터에 두고, 필터라면 순서와 예외 응답을, 인터셉터라면 빠지는 요청이 없는지를 확인해서 처리가 한 번씩 빠짐없이 실행되게 한다. 코드를 쓰기 전에 "이 처리는 컨트롤러가 누구인지 몰라도 할 수 있는가"를 물어보면 둘 자리가 먼저 정해진다.
