# 문제 상황

### SliceResponse 응답에 필드가 안나와요.

```java
public class SliceResponse<T> extends ApiResponse {

    private Boolean hasNext;
    private Integer count;
    private Integer nextId;
}
```

위처럼 `SliceReponse`가 있을 때 응답 테스트를 위해 `TestController`를 생성하고 아래와 같이 응답을 주기로 했다.

```java
public RestResponse sliceTest() {
    return SliceResponse.onSuccess("slice test", false, 1, 0);
}
```

당연히 `SliceResponse`의 모든 필드가 응답으로 나올 줄 알았지만 아니였다. 엥??

![image](https://github.com/Hymin2/Webtoon-review/assets/96197581/f3c849ef-12d6-4365-b6a8-2f016934db66)

# 원인

문제는 간단하게도 get함수가 없기 때문이다. Spring Boot에서 JSON 응답을 하는 경우 JACKSON 라이브러리를 사용하는데, **JACKSON은 getter함수를 활용하여 객체를 JSON으로 변환**한다. 때문에 당연히 사용할 get함수가 없으니 응답으로 나오지 않았다.

# 살펴보기

@RestController에 적힌 설명을 읽어보자.

> A convenience annotation that is itself annotated with @Controller and @ResponseBody.
> Types that carry this annotation are treated as controllers where @RequestMapping methods assume @ResponseBody semantics by default.
> NOTE: @RestController is processed if an appropriate HandlerMapping-HandlerAdapter pair is configured such as the RequestMappingHandlerMapping-RequestMappingHandlerAdapter pair which are the default in the MVC Java config and the MVC namespace.
> Since:
> 4.0
> Author:
> Rossen Stoyanchev, Sam Brannen

대충 `@Controller`와 `@ResponseBody`를 갖고 있고, `HandlerMapping`과 `HandlerAdapter`가 `RequestMappingHandlerMapping`와 `RequestMappingHandlerAdapter`가 사용된다고 한다. `HandlerMapping`은 클라이언트의 요청이 들어왔을 때 적절한 Controller를 찾아주는 역할을 하므로 우리는 요청을 처리하는 Adapter를 살펴보자.

```java
public class DispatcherServlet extends FrameworkServlet {

    protected void doDispatch(HttpServletRequest request, HttpServletResponse response) throws Exception {
      
        ...

        mv = ha.handle(processedRequest, response, mappedHandler.getHandler()); // HandlerAdapter의 handle() 실행
    }
}
```

`DispatcherServlet`은 `HandlerAdapter`를 통해 실제 메소드를 실행한다.

```java
public class RequestMappingHandlerAdapter extends AbstractHandlerMethodAdapter
		implements BeanFactoryAware, InitializingBean {
    protected ModelAndView handleInternal(HttpServletRequest request,
			HttpServletResponse response, HandlerMethod handlerMethod) throws Exception {
        ...

        mav = invokeHandlerMethod(request, response, handlerMethod);
    }

    protected ModelAndView invokeHandlerMethod(HttpServletRequest request,
			HttpServletResponse response, HandlerMethod handlerMethod) throws Exception {
        ...

        invocableMethod.invokeAndHandle(webRequest, mavContainer);
    }
}
```

`RequestMappingHandlerAdapter`는 request와 response 객체를 받아 `invokeHandlerMethod()`에서 실제 메소드를 실행하는 `InvocableHandlerMethod`를 실행한다.

```java
public class ServletInvocableHandlerMethod extends InvocableHandlerMethod {
    public void invokeAndHandle(ServletWebRequest webRequest, ModelAndViewContainer mavContainer,
			Object... providedArgs) throws Exception {

        Object returnValue = invokeForRequest(webRequest, mavContainer, providedArgs);

        ...

        this.returnValueHandlers.handleReturnValue(returnValue, getReturnValueType(returnValue), mavContainer, webRequest);
    }
}
```

위에서 요청을 처리하는 Method를 실행 후 returnValue를 받는다. 받은 returnValue를 returnValueHandler에게 다시 넘겨준다.
그리고 `RequestResponseBodyMethodProcessor`에서

```java
public class RequestResponseBodyMethodProcessor extends AbstractMessageConverterMethodProcessor {
	public void handleReturnValue(@Nullable Object returnValue, MethodParameter returnType,
			ModelAndViewContainer mavContainer, NativeWebRequest webRequest)
			throws IOException, HttpMediaTypeNotAcceptableException, HttpMessageNotWritableException {

		mavContainer.setRequestHandled(true);
		ServletServerHttpRequest inputMessage = createInputMessage(webRequest);
		ServletServerHttpResponse outputMessage = createOutputMessage(webRequest);

		if (returnValue instanceof ProblemDetail detail) {
			outputMessage.setStatusCode(HttpStatusCode.valueOf(detail.getStatus()));
			if (detail.getInstance() == null) {
				URI path = URI.create(inputMessage.getServletRequest().getRequestURI());
				detail.setInstance(path);
			}
		}

		// Try even with null return value. ResponseBodyAdvice could get involved.
		writeWithMessageConverters(returnValue, returnType, inputMessage, outputMessage);
	}
}
```

`writeWithMessageConverters()`에서 드디어 우리가 작성한 `testSlice()` 메소드의 `returnValue`를 변환하는 메소드를 실행한다.

```java
public abstract class AbstractMessageConverterMethodProcessor extends AbstractMessageConverterMethodArgumentResolver
		implements HandlerMethodReturnValueHandler {
    protected <T> void writeWithMessageConverters(@Nullable T value, MethodParameter returnType,
	ServletServerHttpRequest inputMessage, ServletServerHttpResponse outputMessage)
    throws IOException, HttpMediaTypeNotAcceptableException, HttpMessageNotWritableException {
        ...

        List<MediaType> producibleTypes = getProducibleMediaTypes(request, valueType, targetType); // 실행 가능한 MediaType 확인
    }

    protected List<MediaType> getProducibleMediaTypes(HttpServletRequest request, Class<?> valueClass, @Nullable Type targetType) {
	...

        for (HttpMessageConverter<?> converter : this.messageConverters) {
		if (converter instanceof GenericHttpMessageConverter<?> ghmc && targetType != null) {
                    if (ghmc.canWrite(targetType, valueClass, null)) {
			result.addAll(converter.getSupportedMediaTypes(valueClass));
                    }
                }
                else if (converter.canWrite(valueClass, null)) {
                    result.addAll(converter.getSupportedMediaTypes(valueClass));
            }
        }
    }
}
```
![image](https://github.com/Hymin2/Webtoon-review/assets/96197581/78630acc-9c21-44ec-a4c0-80990f6062ee)

이 메소드에서 객체를 JSON으로 변환하는데 위 stack traces를 보면 Java Bean인 `BeanSerializer`를 생성 후 관련 정보를 가지는 `properties`를 저장한다.
`properties`는 아래와 같이 `getter` 메소드와 `setter` 메소드 등과 같은 정보를 가지고 있으며, 이 정보를 토대로 `getter` 함수로부터 값을 가져와 JSON으로 변환한다.

![image](https://github.com/Hymin2/Webtoon-review/assets/96197581/fbc581c8-4fc5-414e-bfd4-459ae7129fd3)

# 참고, Java Bean 이란?

Java Bean이란 Java Bean 규약을 따르는 객체다. (Spring의 Bean과는 다른 개념)
Java Bean 규약은 다음과 같다.

 1. 기본 생성자를 가짐
 2. getter, setter 메소드를 가짐
 3. 두 메소드는 public이여야 함
 4. 멤버 변수는 private로 설정
 5. 직렬화 되어있어야 함 