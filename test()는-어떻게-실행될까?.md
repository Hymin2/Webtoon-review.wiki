# Dispatcher Servlet

Spring Boot에서 요청을 처리하기 위한 핵심인 부분은 `DispatcherServlet`이다. `DispatcherServlet`은 모든 요청을 맨 앞에서 받는 **Front Controller**이다. 요청을 받아 적절한 위치에 요청을 처리할 수 있도록 위임해주는 역할을 하고 있다.

적절한 곳에 요청을 위임하기 위해서 `HandlerMapping`와 `HandlerAdapter`를 사용한다. 요청을 처리할 `Controller`를 찾는 `HandlerMapping`와 실제 요청을 위임 받고 `Controller`를 실행하는 `HandlerAdapter`이다.

![image](https://github.com/user-attachments/assets/3db4a35a-e8e7-44e3-a7f9-c5fea24a5874)

위 이미지는 Spring Boot에서 요청이 처리되는 과정을 시각화한 것이다. 

# Stack Trace 살펴보기

`/test`에 요청을 보내 `Test()`가 실제로 어떻게 실행되는지 살펴보자.

`Test()`가 실행될 때 stack trace를 보면 대략적인 흐름은 다음과 같다.

![image](https://github.com/user-attachments/assets/770054e3-bd53-4a26-a86a-458eb8a70b09)

Spring Boot는 기본적으로 Apache Tomcat을 내장하고 있다. Apache Tomcat이란 Java 기반의 서블릿 컨테이너, 웹 애플리케이션 서버이다. `coyote`는 Http의 요청을 받아 처리하고, `catalina`는 적절한 `Servlet`에게 요청을 위임하는 역할을 하고 있다. Spring Boot에서는 `DispatcherServlet`에 해당한다.

다음으로, 여러 `Filter`를 거치는데 이 과정에서 보안, 로깅 등과 관련한 처리가 여기서 일어난다.

이후 `DispatcherServlet`에서 우리가 작성한 Test()를 실행하기 위한 과정을 거친다.

# DispatcherServlet 살펴보기

`DispatcherServlet`에서 핵심이라고 볼 수 있는 `doDispatch()`의 코드를 살펴보자

```java
protected void doDispatch(HttpServletRequest request, HttpServletResponse response) throws Exception {
                        ...
			try {
                                ...
				mappedHandler = getHandler(processedRequest); // 요청에 알맞은 HandlerMapping 가져옴
				if (mappedHandler == null) {
					noHandlerFound(processedRequest, response);
					return;
				}

				HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler()); // 요청에 알맞은 HandlerAdapter 가져옴

                                ...
		
				mv = ha.handle(processedRequest, response, mappedHandler.getHandler()); // HandlerAdapter에서 요청 실행

				if (asyncManager.isConcurrentHandlingStarted()) {
					return;
				}

				applyDefaultViewName(processedRequest, mv);
				mappedHandler.applyPostHandle(processedRequest, response, mv);
			}
			catch (Exception ex) {
				dispatchException = ex;
			}
			catch (Throwable err) {
				// As of 4.3, we're processing Errors thrown from handler methods as well,
				// making them available for @ExceptionHandler methods and other scenarios.
				dispatchException = new ServletException("Handler dispatch failed: " + err, err);
			}
			processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException); // 요청이 처리된 결과
		}
		catch (Exception ex) {
			triggerAfterCompletion(processedRequest, response, mappedHandler, ex);
		}
		catch (Throwable err) {
			triggerAfterCompletion(processedRequest, response, mappedHandler,
					new ServletException("Handler processing failed: " + err, err));
		}
		finally {
			...
		}
	}
```

우리가 위에서 봤던 Spring Boot의 처리 과정에서 `HandlerMapping`을 찾고, `HandlerAdpater`에게 요청을 위임하는 곳이 바로 `doDispatch()`이다. 

## HandlerMapping

```java
mappedHandler = getHandler(processedRequest); // 요청에 알맞은 HandlerMapping 가져옴
```

위 코드에서 `HandlerMapping`을 찾아오는데, 해당 코드를 들여다보자.

```java
	protected HandlerExecutionChain getHandler(HttpServletRequest request) throws Exception {
		if (this.handlerMappings != null) {
			for (HandlerMapping mapping : this.handlerMappings) {
				HandlerExecutionChain handler = mapping.getHandler(request);
				if (handler != null) {
					return handler;
				}
			}
		}
		return null;
	}
```

해당 코드를 보면 `HandlerMapping`들을 순회하면서 `HandlerExecutionChain`이 null이 아닌 `handler`를 반환하고 있다. `HandlerExecutionChain`의 설명을 보면

> Handler execution chain, consisting of handler object and any handler interceptors. Returned by HandlerMapping's HandlerMapping. getHandler method.

이라고 설명되어 있는데, handler 객체와 handler 인터셉터를 포함하고 있는 객체라고 한다. 이 말만 들어서는 잘 모르겠어 실제 어떤 데이터가 들어있는지 살펴봤다.

![image](https://github.com/user-attachments/assets/ea38b411-14c6-4322-9eb0-164bd6ad9a36)

handler 객체는 HandlerMethod 객체로 우리가 요청한 TestController의 test()가 저장되어 있다. 그 안에 bean과 관련된 객체들을 가지고 있다. 그 외에도 인터셉터 객체들도 있다.

## HandlerAdapter

```java
HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler()); // 요청에 알맞은 HandlerAdapter 가져옴
```

위에서 찾은 HandlerMapping을 토대로 DispatcherServlet은 HandlerAapter를 찾는다. 이것도 마찬가지로 `getHandlerAdapter()`의 안을 들여다 보자.

```java
protected HandlerAdapter getHandlerAdapter(Object handler) throws ServletException {
		if (this.handlerAdapters != null) {
			for (HandlerAdapter adapter : this.handlerAdapters) {
				if (adapter.supports(handler)) {
					return adapter;
				}
			}
		}
		throw new ServletException("No adapter for handler [" + handler +
				"]: The DispatcherServlet configuration needs to include a HandlerAdapter that supports this handler");
	}
```

`getHandlerAdapter()`도 HandlerAdapter를 순회하면서 알맞은 HandlerAdapter를 찾는다. 여기서 `supports()`라는 함수를 통해 처리할 수 있는 요청인지 확인한다. 

![image](https://github.com/user-attachments/assets/c24b975b-9f40-41c8-88a0-aee03a454f54)
![image](https://github.com/user-attachments/assets/c0888459-5dcf-4bfb-9382-f69a214589d1)

`handlerAdapters`는 총 4개의 `HandlerAdapter`객체를 가지고 있으며 그 중 `RequestMappingHandlerAdapter`가 반환됐다. `RequestMappingHandlerAdapter`의 `supports()`는 `RequestMappingHandlerAdapter`의 부모 클래스인 `AbstractHandlerMethodAdapter`에 구현되어 있다.

```java
	public final boolean supports(Object handler) {
		return (handler instanceof HandlerMethod handlerMethod && supportsInternal(handlerMethod));
	}
```

먼저 찾은 `HandlerExecutionChain`객체의 `handler`객체가 `HandlerMethod` 객체이고 `supportsInternal()` 값이 `true`이여야 한다.

```java
	protected boolean supportsInternal(HandlerMethod handlerMethod) {
		return true;
	}
```

`supportsInternal()`은 무조건 true를 반환하고 있어, 결국 `handler`객체가 `HandlerMethod` 객체이면 `true`이다. 

## RequestMappingHandler

```java
mv = ha.handle(processedRequest, response, mappedHandler.getHandler()); // HandlerAdapter에서 요청 실행
```

`RequestMappingHandler`는 요청을 처리 후 `ModelAndView`객체를 반환한다. `handle()`을 들여다 보면 

```java
	public final ModelAndView handle(HttpServletRequest request, HttpServletResponse response, Object handler)
			throws Exception {

		return handleInternal(request, response, (HandlerMethod) handler);
	}
```
`RequestMappingHandler`의 부모 클래스인 `AbstractHandlerMethodAdapter`에서 `handle()`이 실행되고, `handle()`에서는 `handler`를 `HandlerMethod`로 캐스팅 한 후 `handleInternal()`을 실행한다. 마찬가지로 `handleInternal()`을 보면 다음과 같은 코드인데,

```java
	protected ModelAndView handleInternal(HttpServletRequest request,
			HttpServletResponse response, HandlerMethod handlerMethod) throws Exception {

		ModelAndView mav;
		checkRequest(request);

		// Execute invokeHandlerMethod in synchronized block if required.
		if (this.synchronizeOnSession) {
			HttpSession session = request.getSession(false);
			if (session != null) {
				Object mutex = WebUtils.getSessionMutex(session);
				synchronized (mutex) {
					mav = invokeHandlerMethod(request, response, handlerMethod);
				}
			}
			else {
				// No HttpSession available -> no mutex necessary
				mav = invokeHandlerMethod(request, response, handlerMethod);
			}
		}
		else {
			// No synchronization on session demanded at all...
			mav = invokeHandlerMethod(request, response, handlerMethod);
		}

		if (!response.containsHeader(HEADER_CACHE_CONTROL)) {
			if (getSessionAttributesHandler(handlerMethod).hasSessionAttributes()) {
				applyCacheSeconds(response, this.cacheSecondsForSessionAttributeHandlers);
			}
			else {
				prepareResponse(response);
			}
		}

		return mav;
	}
```

```java
mav = invokeHandlerMethod(request, response, handlerMethod);
```

`handlerMethod`객체를 invoke하기 위해 `invokeHandlerMethod()`를 실행한다. 또 `invokeHandlerMethod()`를 살펴보자.

```java
	protected ModelAndView invokeHandlerMethod(HttpServletRequest request,
			HttpServletResponse response, HandlerMethod handlerMethod) throws Exception {

		WebAsyncManager asyncManager = WebAsyncUtils.getAsyncManager(request);
		AsyncWebRequest asyncWebRequest = WebAsyncUtils.createAsyncWebRequest(request, response);
		asyncWebRequest.setTimeout(this.asyncRequestTimeout);

		asyncManager.setTaskExecutor(this.taskExecutor);
		asyncManager.setAsyncWebRequest(asyncWebRequest);
		asyncManager.registerCallableInterceptors(this.callableInterceptors);
		asyncManager.registerDeferredResultInterceptors(this.deferredResultInterceptors);

		// Obtain wrapped response to enforce lifecycle rule from Servlet spec, section 2.3.3.4
		response = asyncWebRequest.getNativeResponse(HttpServletResponse.class);

		ServletWebRequest webRequest = (asyncWebRequest instanceof ServletWebRequest ?
				(ServletWebRequest) asyncWebRequest : new ServletWebRequest(request, response));

		WebDataBinderFactory binderFactory = getDataBinderFactory(handlerMethod);
		ModelFactory modelFactory = getModelFactory(handlerMethod, binderFactory);

		ServletInvocableHandlerMethod invocableMethod = createInvocableHandlerMethod(handlerMethod);
		if (this.argumentResolvers != null) {
			invocableMethod.setHandlerMethodArgumentResolvers(this.argumentResolvers);
		}
		if (this.returnValueHandlers != null) {
			invocableMethod.setHandlerMethodReturnValueHandlers(this.returnValueHandlers);
		}
		invocableMethod.setDataBinderFactory(binderFactory);
		invocableMethod.setParameterNameDiscoverer(this.parameterNameDiscoverer);
		invocableMethod.setMethodValidator(this.methodValidator);

		ModelAndViewContainer mavContainer = new ModelAndViewContainer();
		mavContainer.addAllAttributes(RequestContextUtils.getInputFlashMap(request));
		modelFactory.initModel(webRequest, mavContainer, invocableMethod);
		mavContainer.setIgnoreDefaultModelOnRedirect(this.ignoreDefaultModelOnRedirect);

		if (asyncManager.hasConcurrentResult()) {
			Object result = asyncManager.getConcurrentResult();
			Object[] resultContext = asyncManager.getConcurrentResultContext();
			Assert.state(resultContext != null && resultContext.length > 0, "Missing result context");
			mavContainer = (ModelAndViewContainer) resultContext[0];
			asyncManager.clearConcurrentResult();
			LogFormatUtils.traceDebug(logger, traceOn -> {
				String formatted = LogFormatUtils.formatValue(result, !traceOn);
				return "Resume with async result [" + formatted + "]";
			});
			invocableMethod = invocableMethod.wrapConcurrentResult(result);
		}

		invocableMethod.invokeAndHandle(webRequest, mavContainer);
		if (asyncManager.isConcurrentHandlingStarted()) {
			return null;
		}

		return getModelAndView(mavContainer, modelFactory, webRequest);
	}
```

굉장히 코드가 길지만 핵심만 보자면

```java
ServletInvocableHandlerMethod invocableMethod = createInvocableHandlerMethod(handlerMethod);
```

```java
invocableMethod.invokeAndHandle(webRequest, mavContainer);
```

위 두 부분이다. `HandlerMethod`객체를 통해 `ServletInvocableHandlerMethod`객체를 생성 후 `invokeAndHandle()`를 실행한다.

## ServletInvocableHandlerMethod과 InvocableHandlerMethod
`ServletInvocableHandlerMethod`은 이렇게 설명되어 있다.

> Extends InvocableHandlerMethod with the ability to handle return values through a registered HandlerMethodReturnValueHandler and also supports setting the response status based on a method-level @ResponseStatus annotation.
> A null return value (including void) may be interpreted as the end of request processing in combination with a @ResponseStatus annotation, a not-modified check condition (see ServletWebRequest. checkNotModified(long)), or a method argument that provides access to the response stream.

대충 살펴보자면 `InvocableHandlerMethod`를 상속 받았으며, `HandlerMethodReturnValueHandler`를 통해 return되는 values를 처리할 수 있고, response status를 설정하는 것을 지원한다고 한다.

`InvocableHandlerMethod`의 설명도 살펴보면

> Extension of HandlerMethod that invokes the underlying method with argument values resolved from the current HTTP request through a list of HandlerMethodArgumentResolver.

`HandlerMethod`를 상속 받았으며, HTTP 요청으로부터 `HandlerMethodArgumentResolver`의 리스트를 통해 처리된 arguemnt values들로 method를 호출한다고 한다. 

요약하면 `ServletInvocableHandlerMethod`는 method를 실행하고 return되는 값들을 처리하고, `InvocableHandlerMethod`는 실제로 method를 실행하는 객체인 것 같다.

그렇다면 실제 코드를 들여다보자.

```java
	public void invokeAndHandle(ServletWebRequest webRequest, ModelAndViewContainer mavContainer,
			Object... providedArgs) throws Exception {

		Object returnValue = invokeForRequest(webRequest, mavContainer, providedArgs);
		setResponseStatus(webRequest);

		if (returnValue == null) {
			if (isRequestNotModified(webRequest) || getResponseStatus() != null || mavContainer.isRequestHandled()) {
				disableContentCachingIfNecessary(webRequest);
				mavContainer.setRequestHandled(true);
				return;
			}
		}
		else if (StringUtils.hasText(getResponseStatusReason())) {
			mavContainer.setRequestHandled(true);
			return;
		}

		mavContainer.setRequestHandled(false);
		Assert.state(this.returnValueHandlers != null, "No return value handlers");
		try {
			this.returnValueHandlers.handleReturnValue(
					returnValue, getReturnValueType(returnValue), mavContainer, webRequest);
		}
		catch (Exception ex) {
			if (logger.isTraceEnabled()) {
				logger.trace(formatErrorForReturnValue(returnValue), ex);
			}
			throw ex;
		}
	}
```

```java
	public Object invokeForRequest(NativeWebRequest request, @Nullable ModelAndViewContainer mavContainer,
			Object... providedArgs) throws Exception {

		Object[] args = getMethodArgumentValues(request, mavContainer, providedArgs);
		if (logger.isTraceEnabled()) {
			logger.trace("Arguments: " + Arrays.toString(args));
		}

		if (shouldValidateArguments() && this.methodValidator != null) {
			this.methodValidator.applyArgumentValidation(
					getBean(), getBridgedMethod(), getMethodParameters(), args, this.validationGroups);
		}

		Object returnValue = doInvoke(args);

		if (shouldValidateReturnValue() && this.methodValidator != null) {
			this.methodValidator.applyReturnValueValidation(
					getBean(), getBridgedMethod(), getReturnType(), returnValue, this.validationGroups);
		}

		return returnValue;
	}
```