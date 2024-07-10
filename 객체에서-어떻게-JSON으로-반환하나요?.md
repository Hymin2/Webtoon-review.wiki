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

# 원인

문제는 간단하게도 get함수가 없기 때문이다. **Spring Boot는 get함수를 활용하여 객체를 JSON으로 변환**하는데, 당연히 사용할 get함수가 없으니 응답으로 나오지 않았다.

# 살펴보기

@RestController에 적힌 설명을 읽어보자.

> A convenience annotation that is itself annotated with @Controller and @ResponseBody.
> Types that carry this annotation are treated as controllers where @RequestMapping methods assume @ResponseBody semantics by default.
> NOTE: @RestController is processed if an appropriate HandlerMapping-HandlerAdapter pair is configured such as the RequestMappingHandlerMapping-RequestMappingHandlerAdapter pair which are the default in the MVC Java config and the MVC namespace.
> Since:
> 4.0
> Author:
> Rossen Stoyanchev, Sam Brannen

대충 `@Controller`와 `@ResponseBody`를 갖고 있고, `HandlerMapping`과 `HandlerAdapter`가 `RequestMappingHandlerMapping`와 `RequestMappingHandlerAdapter`가 사용된다고 한다. 이제 이 부분을 살펴보자.




