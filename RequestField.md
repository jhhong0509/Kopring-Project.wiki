## 그냥 val로 했을 때의 문제점
우선 val로 했을 때의 코드는 다음과 같습니다.
``` kotlin
class CreatePostRequest (
    @field:NotBlank
    val title: String

    @field:NotBlank
    val content: String
)
```
하지만 다음과 같은 json으로 요청을 보내면 ExceptionHandling이 제대로 동작하지 않습니다.
``` json
{
     "title": "title111"
}
```
이유는 **Kotlin이 기본적으로 final 필드로 선언하기 때문에 content에 null이 할당되는 순간 오류가 발생**하게 됩니다.
## Nullable Request 사용
따라서 **request를 Nullable로 변경**해야 합니다.
``` kotlin
class CreatePostRequest (
    @field:NotBlank
    val title: String?

    @field:NotBlank
    val content: String?
)
```
## lateinit 사용
하지만 이렇게 하면 request를 사용할 때 null처리를 해야하기 때문에 귀찮을 수 있습니다.
마지막으로 다음과 같이 설정해줍니다.
``` kotlin
class CreatePostRequest {
    @field:NotBlank
    lateinit var title: String
        private set

    @field:NotBlank
    lateinit var content: String
        private set
}
```
Request는 조금 복잡해질 수 있겠지만, 사용하는 곳이 훨씬 간단해지기 때문에 이런 방법을 선호하는 편 입니다.