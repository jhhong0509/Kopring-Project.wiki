## 기존 TokenFilter에서 발생한 문제점
우선, 저는 Spring Security에서 Jwt Token을 이용한 인증/인가를 하기 위해 TokenFilter를 만들어서 사용했습니다.  
즉, TokenFilter는 Dispatcher Servlet보다 훨씬 앞단에서 요청을 받는 역할을 하도록 했습니다.  
하지만, Spring에서 지원하는 `@ControllerAdvice`는 Dispatcher Servlet에서 발생한 예외를 Wrapping하게 됩니다.  
따라서 **@ControllerAdvice의 @ExceptionHandler는 TokenFilter에서 발생한 예외를 Handling할 수 없었습니다.**  
<br>
## 해결 방법
이를 해결하기 위해서 ExceptionHandler 외에도 **ExceptionFilter**를 만들게 되었습니다.  
ExceptionFilter는 TokenFilter 바로 앞 단에 위치해서 **요청에서 발생한 모든 예외를 Handling**하는 역할을 해줍니다.  
모든 Exception을 TokenFilter에서 처리해도 되지만, TokenFilter에서 발생한 예외 외에는 ExceptionHandler가 처리하는게 깔끔해 보여서 ExceptionHandler를 사용했습니다.