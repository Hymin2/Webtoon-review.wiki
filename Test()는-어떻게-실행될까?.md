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
		HttpServletRequest processedRequest = request;
		HandlerExecutionChain mappedHandler = null;
		boolean multipartRequestParsed = false;

		WebAsyncManager asyncManager = WebAsyncUtils.getAsyncManager(request);

		try {
			ModelAndView mv = null;
			Exception dispatchException = null;

			try {
				processedRequest = checkMultipart(request);
				multipartRequestParsed = (processedRequest != request);

				// Determine handler for the current request.
				mappedHandler = getHandler(processedRequest);
				if (mappedHandler == null) {
					noHandlerFound(processedRequest, response);
					return;
				}

				// Determine handler adapter for the current request.
				HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());

				// Process last-modified header, if supported by the handler.
				String method = request.getMethod();
				boolean isGet = HttpMethod.GET.matches(method);
				if (isGet || HttpMethod.HEAD.matches(method)) {
					long lastModified = ha.getLastModified(request, mappedHandler.getHandler());
					if (new ServletWebRequest(request, response).checkNotModified(lastModified) && isGet) {
						return;
					}
				}

				if (!mappedHandler.applyPreHandle(processedRequest, response)) {
					return;
				}

				// Actually invoke the handler.
				mv = ha.handle(processedRequest, response, mappedHandler.getHandler());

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
			processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException);
		}
		catch (Exception ex) {
			triggerAfterCompletion(processedRequest, response, mappedHandler, ex);
		}
		catch (Throwable err) {
			triggerAfterCompletion(processedRequest, response, mappedHandler,
					new ServletException("Handler processing failed: " + err, err));
		}
		finally {
			if (asyncManager.isConcurrentHandlingStarted()) {
				// Instead of postHandle and afterCompletion
				if (mappedHandler != null) {
					mappedHandler.applyAfterConcurrentHandlingStarted(processedRequest, response);
				}
			}
			else {
				// Clean up any resources used by a multipart request.
				if (multipartRequestParsed) {
					cleanupMultipart(processedRequest);
				}
			}
		}
	}
```