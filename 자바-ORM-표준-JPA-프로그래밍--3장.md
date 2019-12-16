## JPA 제공기능
* 설계부분 - 엔티티와 테이블 매핑
* 사용부분 - 매핑한 엔티티 사용

## 3.1 엔티티 매니저 팩토리와 엔티티 매니저
![](https://images.velog.io/post-images/conatuseus/38dac7b0-cff5-11e9-825d-1977adc755dc/image.png)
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
![](https://images.velog.io/post-images/conatuseus/3861eed0-d482-11e9-9b0f-dd1a4f570095/image.png)

## 3.4 영속성 컨텍스트의 특징
* 영속상태는 식별자값이 반드시 있어야 한다. (식별자값 - @Id로 테이블의 기본 키와 매핑한 값)
* 일반적으로 트랜잭션을 커밋하는 순간 DB에 반영 - flush
* 1차캐시
* 동일성 보장
* 트랜잭션을 지원하는 쓰기 지연
* 변경 감지
* 지연 로딩

### 3.4.1 엔티티 조회
#### 1차캐시에서 조회
```java
//엔티티 생성(비영속)
Member member = new Memeber();
member.setId("member1")
member.setUser("회원1");

//1차 캐시에 저장(영속) 
em.persist(member); //--> @Id="memeber", Entity=Member.entity

//1차 캐시에서 조회
Member findMember = em.find(Member.class, "member1");
```
![](https://images.velog.io/post-images/conatuseus/996d15e0-d08d-11e9-9f4f-632c92c19a43/image.png)

#### 데이터베이스에서 조회
```java
em.find(Member.class, "member2"); // 1. member2 조회
// 2. member2가 1차캐시에 없으므로 DB조회
// 3. 조회한 데이터로 엔티티생성 후 1차캐시에 저장(영속)
// 4. 엔티티 반환
```
![](https://images.velog.io/post-images/conatuseus/d39dcef0-d095-11e9-a3f7-3fdb1399ac5a/image.png)
> 1차 캐시는 한 트랜잭션 안에서만 효과가 있기 때문에 성능상 이점이 크지는 않다.

#### 영속 엔티티의 동일성 보장
```java
Member a = em.find(Member.class, "member1");
Member b = em.find(Member.class, "member1");

System.out.println(a == b); 
//--> 1차캐시에 있는 같은 엔티티 인스턴스를 반환하므로 참! 
//--> 영속성 컨텍스트는 성능상 이점과 엔티티 동일성 보장
```

### 3.4.2 엔티티 등록
```java
EntityManager em = emf.createEntityManager();
EntityTransaction transaction = em.getTransaction();
// 엔티티 매니저는 데이터 변경 시 트랜잭션을 시작해야 한다
transaction.begin(); // 트랜잭션 시작

em.persist(memberA);
em.persist(memberB);
// 여기까지 INSERT SQL을 데이터베이스에 보내지 않는다.

transaction.commit(); // 트랜잭션 커밋
```
![](https://images.velog.io/post-images/conatuseus/d4a2fb30-d09b-11e9-a657-a958e5af4073/image.png)
![](https://images.velog.io/post-images/conatuseus/51c8cae0-d09c-11e9-b275-49c1db32880d/image.png)
![](https://images.velog.io/post-images/conatuseus/eb6c9c30-d09c-11e9-b0db-1597a34a142f/image.png)
`트랜잭션을 commit하면, 엔티티 매니저는 영속성 컨텍스트를 플러시(flush) 한다. 플러시는 영속성 컨텍스트의 변경 내용을 데이터베이스에 동기화하는 작업인데 이때 등록, 수정, 삭제한 엔티티를 데이터베이스에 반영한다.`

### 3.4.3 엔티티 수정
SQL을 사용하면 수정 쿼리를 직접 작성 -> 프로젝트가 점점 커지고 요구사항이 늘어나면서 수정 쿼리도 점점 추가 -> 수정 쿼리가 많아지는 것은 물론이고 비지니스 로직을 분석하기 위해 SQL을 계속 확인해야 하는 문제점 발생 -> 결국 직접적이든 간접적이든 비지니스 로직이 SQL에 의존하게 됨.
#### 변경감지
```java
EntityManager em = emf.createEntityManager();
EntityTransaction transaction = em.getTransaction();
transaction.begin() // 트랜잭션 시작

// 영속 엔티티 조회
Member memberA = em.find(Member.class, "memberA");

// 영속 엔티티 데이터 수정
memberA.setUsername("hi");
memberA.setAge(10);

transaction.commit(); // 트랜잭션 커밋
```
![](https://images.velog.io/post-images/conatuseus/b5d57200-d0a0-11e9-90a8-3bdc8e61daef/image.png)
1. 트랜잭션을 커밋하면 엔티티 매니저 내부에서 먼저 플러시(flush())가 호출된다.
2. 엔티티와 스냅샷을 비교해서 변경된 엔티티를 찾는다.
3. 변경된 엔티티가 있으면 수정 쿼리를 생성해서 쓰기 지연 SQL 저장소에 보낸다.
4. 쓰기 지연 저장소의 SQL을 데이터베이스에 보낸다.
5. 데이터베이스 트랜잭션을 커밋한다.

> 변경 감지는 영속성 컨텍스트가 관리하는 영속 상태의 엔티티에만 적용된다
비영속, 준영속처럼 영속성 컨텍스트의 관리를 받지 못하는 엔티티는 값을 변경해도 데이터베이스에 반영되지 않는다

- JPA의 기본 전략은 엔티티의 모든 필드를 업데이트 한다. 모든 필드를 업데이트하면 데이터베이스에 보내는 데이터 전송량이 증가하는 단점이 있지만, 다음과 같은 장점으로 인해 모든 필드를 업데이트 한다.
* 모든 필드를 사용하면 수정 쿼리가 항상 같다. 따라서 애플리케이션 로딩 시점에 수정 쿼리를 미리 생성해두고 재사용할 수 있다.
* 데이터베이스에 동일한 쿼리를 보내면 데이터베이스는 이전에 한 번 파싱된 쿼리를 재사용할 수 있다.

> 필드가 많거나 저장되는 데이터가 너무 큰 경우 하이버네이트 확장기능을 사용해 동적 UPDATE SQL 생성 전략 선택

### 3.4.4 엔티티 삭제
```java
Member memberA = em.find(Member.class, "memberA");
em.remove(memberA);
```
## 3.5 플러시
1. 변경 감지가 동작해 영속성 컨텍스트에 있는 모든 엔티티를 스냅샷과 비교해서 수정된 엔티티 찾음
2. 수정된 엔티티는 수정 쿼리를 만들어 쓰기 지연 SQL 저장소에 등록
3. 쓰기 지연 SQL 저장소의 쿼리를 데이터베이스에 전송(등록, 수정, 삭제 쿼리)
#### 플러시 방법 3가지
* em.flush() 직접호출
* 트랜잭션 커밋 시 자동호출
* JPQL 쿼리 실행 시 자동호출
#### 플러시모 모드 옵션
* FlushModeType.AUTO : 커밋이나 쿼리 실행 시 플러시(기본값)
* FlushModeType.COMMIT : 커밋할 때만 플러시

## 3.6 준영속
* em.detach(entity): 특정 엔티티 준영속 상태로 전환
```java
Member member = new Member();
member.setId("memberA");
member.setUsername("회원A");

// member 엔티티를 영속 상태로
em.persist(member);

// member 엔티티를 영속성 컨텍스트에서 분리, 준영속 상태
em.detach(member);

transaction.commit();
```
* em.clear(): 영속성 컨텍스트 초기화
```java
// 엔티티 조회, 영속 상태
Member member = em.find(Member.class, "memberA");

em.clear();  // 영속성 컨텍스트 초기화

// 준영속 상태
member.setUsername("changeName");
```
* em.close(): 영속성 컨텍스트 종료
```java
em.close();
```
* 비영속에 가까움
* 식별자 값을 가지고 있음
* 지연로딩 불가능 - 영속성 컨텍스트가 관리하지 않으므로...
#### 병합 : merge()
`준영속/비영속 상태의 엔티티를 받아 새로운 영속상태의 엔티티로 반환`
```java
//merge 메소드 정의
public <T> T merge(T entity);
Member member = em.merge(member)
```