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
	protected void writeInternal(Object object, @Nullable Type type, HttpOutputMessage outputMessage)
			throws IOException, HttpMessageNotWritableException {

		MediaType contentType = outputMessage.getHeaders().getContentType();
		JsonEncoding encoding = getJsonEncoding(contentType);

		Class<?> clazz = (object instanceof MappingJacksonValue mappingJacksonValue ?
				mappingJacksonValue.getValue().getClass() : object.getClass());
		ObjectMapper objectMapper = selectObjectMapper(clazz, contentType);
		Assert.state(objectMapper != null, () -> "No ObjectMapper for " + clazz.getName());

		OutputStream outputStream = StreamUtils.nonClosing(outputMessage.getBody());
		try (JsonGenerator generator = objectMapper.getFactory().createGenerator(outputStream, encoding)) {
			writePrefix(generator, object);

			Object value = object;
			Class<?> serializationView = null;
			FilterProvider filters = null;
			JavaType javaType = null;

			objectWriter = customizeWriter(objectWriter, javaType, contentType);
			objectWriter.writeValue(generator, value);

			writeSuffix(generator, object);
			generator.flush();
		}
	}
```
위를 보면 `ObjectWrite`를 통해서 응답을 생성하는데 이때 객체가 JSON으로 직렬화가 일어난다.

![image](https://github.com/Hymin2/Webtoon-review/assets/96197581/91cb2871-d1c0-4255-a4cb-2a93f9f97488)

stack traces를 보면 최종적으로 `BeanPropertyWriter` 에서 `serializeAsField()`가 실행되는데 이 부분에서 `getter` 메소드가 사용된다.

```java
    public void serializeAsField(Object bean, JsonGenerator gen,
            SerializerProvider prov) throws Exception {
        // inlined 'get()'
        final Object value = (_accessorMethod == null) ? _field.get(bean)
                : _accessorMethod.invoke(bean, (Object[]) null);

        // Null handling is bit different, check that first
        if (value == null) {
            // 20-Jun-2022, tatu: Defer checking of null, see [databind#3481]
            if((_suppressableValue != null)
                    && prov.includeFilterSuppressNulls(_suppressableValue)) {
                return;
            }
            if (_nullSerializer != null) {
                gen.writeFieldName(_name);
                _nullSerializer.serialize(null, gen, prov);
            }
            return;
        }
        // then find serializer to use
        JsonSerializer<Object> ser = _serializer;
        if (ser == null) {
            Class<?> cls = value.getClass();
            PropertySerializerMap m = _dynamicSerializers;
            ser = m.serializerFor(cls);
            if (ser == null) {
                ser = _findAndAddDynamic(m, cls, prov);
            }
        }
        // and then see if we must suppress certain values (default, empty)
        if (_suppressableValue != null) {
            if (MARKER_FOR_EMPTY == _suppressableValue) {
                if (ser.isEmpty(prov, value)) {
                    return;
                }
            } else if (_suppressableValue.equals(value)) {
                return;
            }
        }
        // For non-nulls: simple check for direct cycles
        if (value == bean) {
            // four choices: exception; handled by call; pass-through or write null
            if (_handleSelfReference(bean, gen, prov, ser)) {
                return;
            }
        }
        gen.writeFieldName(_name);
        if (_typeSerializer == null) {
            ser.serialize(value, gen, prov);
        } else {
            ser.serializeWithType(value, gen, prov, _typeSerializer);
        }
    }
```

![image](https://github.com/Hymin2/Webtoon-review/assets/96197581/6c481c56-3ac9-4f58-8cdd-b871c985eaff)

`accessoMethod`가 `getter`인 모습

# 참고, Java Bean 이란?

Java Bean이란 Java Bean 규약을 따르는 객체다. (Spring의 Bean과는 다른 개념)
Java Bean 규약은 다음과 같다.

 1. 기본 생성자를 가짐
 2. getter, setter 메소드를 가짐
 3. 두 메소드는 public이여야 함
 4. 멤버 변수는 private로 설정
 5. 직렬화 되어있어야 함 