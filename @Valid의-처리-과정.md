# @Valid란?

`@Valid`는 Controller에 들어온 파라미터를 검증할 때 사용하는 Annotation이다. 검증하고자 하는 파라미터에 `@Valid` Annotation을 붙여주고, 다음과 같이 원하는 Annotation과 패턴을 입력해주면 된다.

![image](https://github.com/user-attachments/assets/e940748d-8b45-43cc-a94e-7867f1d2bebe)

# 실행 결과

위 `LoginInfo` class에서 패턴에 적합하지 않은 값을 보내면 다음과 같은 결과가 나온다.

![image](https://github.com/user-attachments/assets/755437ef-0268-4a34-9fa1-6e9c4f0ccccc)


# 처리되는 과정

`DispatcherServlet`을 살펴보자.

```java

mv = ha.handle(processedRequest, response, mappedHandler.getHandler()); // Handler 실행

    catch (Exception ex) {
        dispatchException = ex;
    }
    ...
processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException);

```

`doDispatch()`에 핸들러에게 처리를 요청하는데, 실행 중 `Exception`이 발생한다. 발생한 예외를 살펴보면 `MethodArgumentNotValidException`이 발생한다.

![image](https://github.com/user-attachments/assets/f479310c-f878-4582-ae61-59cd4323118b)

위 cause 내용을 보면 **Validation failed for argument[0] in RestResponse...** 이라고 나와있는 것을 볼 수 있다.

```java
private void processDispatchResult(HttpServletRequest request, HttpServletResponse response,
			@Nullable HandlerExecutionChain mappedHandler, @Nullable ModelAndView mv,
			@Nullable Exception exception) throws Exception {

		boolean errorView = false;

		if (exception != null) {
			if (exception instanceof ModelAndViewDefiningException mavDefiningException) {
				logger.debug("ModelAndViewDefiningException encountered", exception);
				mv = mavDefiningException.getModelAndView();
			}
			else {
				Object handler = (mappedHandler != null ? mappedHandler.getHandler() : null);
				mv = processHandlerException(request, response, handler, exception);
				errorView = (mv != null);
			}
		}
      ...
}

```
`processDispatchResult()`에서 `exception`이 `null`이 아니므로 `exception`을 처리한다. 

