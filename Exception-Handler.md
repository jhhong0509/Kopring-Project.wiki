우선, 나는 Spring Security에서 Jwt Token을 이용한 인증/인가를 하기 위해 TokenFilter를 이용했다.  
즉, TokenFilter는 Dispatcher Servlet보다 훨씬 앞단에서 요청을 받는 역할을 했다.  
하지만, Spring에서 지원하는 `@ControllerAdvice`는 Dispatcher Servlet에서 발생한 예외를 Wrapping하게 된다.  
따라서 **@ControllerAdvice의 @ExceptionHandler는 TokenFilter에서 발생한 예외를 Handling할 수 없다.**  
<br>
이를 해결하기 위해서 ExceptionHandler 외에도 **ExceptionFilter**를 만들게 되었다.  
ExceptionFilter는 TokenFilter 앞 단에 위치해서 **요청에서 발생한 모든 예외를 Handling**하는 역할을 한다.