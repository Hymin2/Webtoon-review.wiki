# SliceResponse 응답에 필드가 안나와요.

## 문제 상황

```java
public class SliceResponse<T> extends ApiResponse {

    private Boolean hasNext;
    private Integer count;
    private Integer nextId;
}
```