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