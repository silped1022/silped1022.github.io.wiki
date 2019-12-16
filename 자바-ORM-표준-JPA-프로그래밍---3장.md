### JPA 제공기능
* 설계부분 - 엔티티와 테이블 매핑
* 사용부분 - 매핑한 엔티티 사용

### EntityManager
* 엔티티 저장/수정/삭제/조회 등 처리
* 엔티티를 저장하는 가상의 데이터베이스로 생각하면 됨.

```java
// 공장 만들기, 비용 아주 높음.
EntityManagerFactory emf = Persistence.createEntityManagerFactory("jpabook");
```

#### persistence.xml
```xml
<persistence-unit name="jpabook">
...
</persistence-unit>
```

```java
// 공장에서 매니저 생성, 비용 거의 없음.
EntityManager em = emf.createEntityuManager();
```