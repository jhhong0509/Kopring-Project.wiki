## 모두 primary constructor에 넣으면 안될까?
우선 모두 Primary Constructor에 넣지 않은 이유는 각각의 이유가 있을 수 있다.  
그 중 내가 겪은 몇 가지 문제들은 다음과 같다.
- var를 사용해야 할 때, private setter를 사용하도록 지정할 수 없다.
- AUTO_INCREMENT 컬럼 등 자동으로 설정되는 컬럼은 null로 지정해야 하는데, null처리가 번거롭다.

## 내가 만든 Kotlin Entity
``` kotlin
@Entity
@EntityListeners(AuditingEntityListener::class)
class Post(
    title: String,

    content: String,

    @ManyToOne
    @JoinColumn(name = "user_id")
    val user: User
) {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0

    @NotNull
    var title = title
        protected set

    @NotNull
    var content = content
        protected set

    @CreatedDate
    @NotNull
    var createdDate: LocalDateTime? = null
        protected set

    fun update(title: String, content: String) {
        this.title = title
        this.content = content
    }
}
```
> Java에 비해 조금 복잡할 수는 있습니다.

entity의 Proxy 때문에 setter를 protected 로 지정했습니다.  
또한 `@GeneratedValue(strategy = GenerationType.IDENTITY)`의 값을 0으로 지정하면 알아서 AUTO_INCREMENT 값을 할당해 주기 때문에 0으로 초기화했습니다.