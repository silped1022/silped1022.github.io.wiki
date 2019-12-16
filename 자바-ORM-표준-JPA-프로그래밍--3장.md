## JPA 제공기능
* 설계부분 - 엔티티와 테이블 매핑
* 사용부분 - 매핑한 엔티티 사용

## 3.1 엔티티 매니저 팩토리와 엔티티 매니저
https://images.velog.io/post-images/conatuseus/38dac7b0-cff5-11e9-825d-1977adc755dc/image.png
### EntityManagerFactory
* 생성 비용 높음
* 여러 스레드가 동시접근해도 안전함(thread safe)
* 생성 시 connection-pool 생성

### EntityManager
* 엔티티 저장/수정/삭제/조회 등 처리
* 엔티티를 저장하는 가상의 데이터베이스로 생각하면 됨.
* 생성비용 낮음
* 여러 스레드 동시접근 시 동시성 문제 발생.(non thread safe)

#### persistence.xml
```xml
<persistence-unit name="jpabook">
...
</persistence-unit>
```

#### 공장 만들기, 비용 아주 높음.
```java
EntityManagerFactory emf = Persistence.createEntityManagerFactory("jpabook");
```

#### 공장에서 매니저 생성, 비용 거의 없음.
```java
EntityManager em = emf.createEntityuManager();
```

## 3.2 영속성 컨텍스트란?
* 엔티티 영구저장환경
* 엔티티 매니저 생성 시 하나가 만들어짐
#### 엔티티 매니저를 사용해 회원 엔티티를 영속성 컨텍스트에 저장
```java
em.persist(member);
```

## 3.3 엔티티의 생명주기
* 비영속(new/transient) : 영속성 컨텍스트와 전혀 관계없는 상태
```java
Member member = new Member();
member.setId("member1");
member.setUser("회원1");
```
* 영속(managed) : 영속성 컨텍스트에 저장된 상태
```java
em.perstst(member);
```
* 준영속(detached) : 영속성 컨텍스트에 저장되었다가 분리된 상태
```java
em.detach(member);
// 영속성 컨텍스트를 닫거나..
em.close();
// 영속성 컨텍스트를 초기화 하거나..
em.clear();
```
* 삭제(removed) : 삭제된 상태
```java
em.remove(member);
```

## 3.4 영속성 컨텍스트의 특징
* 영속상태는 식별자값이 반드시 있어야 한다. (식별자값 - @Id로 테이블의 기본 키와 매핑한 값)
* 일반적으로 트랜잭션을 커밋하는 순간 DB에 반영 - flush
* 1차캐시
* 동일성 보장
* 트랜잭션을 지원하는 쓰기 지연
* 변경 감지
* 지연 로딩

### 3.4.1 엔티티 조회
#### 영속성 컨텍스트의 내부캐시(1차 캐시) - 영속성 상태의 엔티티 저장
```java
//엔티티 생성(비영속)
Member member = new Memeber();
member.setId("member1")
member.setUser("회원1");
//엔티티 영속
em.persist(member); //--> @Id="memeber", Entity=Member.entity
```

