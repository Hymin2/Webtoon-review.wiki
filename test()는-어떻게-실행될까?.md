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