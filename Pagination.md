## Offset을 사용하지 않은 이유
Offset은 간단하게 말해서 **Buffer에 Row들을 올린 뒤 버림 하는 것**이다.
<br>
![img](https://www.sqlservertutorial.net/wp-content/uploads/SQL-Server-OFFSET-FETCH.png)
<br>
이러한 방식은 Row의 수가 적을 때에는 크게 상관이 없지만, Row가 늘어나면 해당하는 모든 Row들을 Select해야하기 때문에 성능이 저하된다.
<br>
![img](https://www.eversql.com/wp-content/uploads/2017/07/offset_vs_seek_method_slow_order_by_limit.png)
<br>
따라서 기본적으로 Spring Data 에서 지원하던 Pageable 대신 QueryDSL을 이용한 Custom Pagination을 이용했다.
