# Dispatcher Servlet

Spring Boot에서 요청을 처리하기 위한 핵심인 부분은 `DispatcherServlet`이다. `DispatcherServlet`은 모든 요청을 맨 앞에서 받는 **Front Controller**이다. 요청을 받아 적절한 위치에 요청을 처리할 수 있도록 위임해주는 역할을 하고 있다.

적절한 곳에 요청을 위임하기 위해서 `HandlerMapping`와 `HandlerAdapter`를 사용한다. 요청을 처리할 `Controller`를 찾는 `HandlerMapping`와 실제 요청을 위임 받고 `Controller`를 실행하는 `HandlerAdapter`이다.

![image](https://github.com/user-attachments/assets/3db4a35a-e8e7-44e3-a7f9-c5fea24a5874)

위 이미지는 Spring Boot에서 요청이 처리되는 과정을 시각화한 것이다. 

# 코드 살펴보기

`/test`에 요청을 보내 Test()가 실제로 어떻게 실행되는지 살펴보자.

Test()가 실행될 때 stack trace를 보면 대략적인 흐름은 다음과 같다.

![image](https://github.com/user-attachments/assets/770054e3-bd53-4a26-a86a-458eb8a70b09)

