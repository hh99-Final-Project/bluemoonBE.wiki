# 1️⃣ 도입 이유
유저 정보를 UserId를 제외한 다른 값으로 조회할 경우 포인트 정보를 찾는 쿼리를 한번만 발생시키기 위해 도입.

# 2️⃣ 문제 상황
### User 정보를 찾을 때 항상 point 정보를 찾는 쿼리가 발생해 쿼리가 2번씩 나가는 문제가 발생.

<img src="https://user-images.githubusercontent.com/81352857/170821299-09c81625-0b89-4c4b-bb4e-c2e373193fa8.png"  width="400" height="500"/>


### DB에 있는 user 테이블은 연관관계 주인이 아니기 때문에 point 필드를 가지고 있지 않아 반드시 point를 조회 해야 하는 문제가 발생.

![1](https://user-images.githubusercontent.com/81352857/170821961-4161d1ec-47dd-4617-9db0-64a6c2aa1ce6.png)


# 3️⃣ 해결 방안
1. fetch join을 이용해 user정보를 찾을 때 point 정보를 같이 찾는다.
2. @EntityGraph 어노테이션을 이용해 user 정보를 찾을 때 point 정보를 같이 찾는다.

# 4️⃣ 의견 조율
사실상 위의 2가지 방법은 이름만 다를 뿐 기능이 똑같다. 따라서 **@EntityGraph**를 사용하기로 결정.

# 5️⃣ 의견 결정
@EntityGraph를 이용해 user 정보를 찾을 때 point 정보를 fetch join으로 같이 찾아온다.
```java
public interface UserRepository extends JpaRepository<User, Long> {

    boolean existsByNickname(String nickname);

    Optional<User> findByNickname(String nickname);

    Optional<User> findByUsernameAndType(String email, String type);

    @EntityGraph(attributePaths = "point")
    Optional<User> findByUsername(String username);
}
```

### ✅ username으로 유저를 찾을 때 point를 같이 찾아오는걸 확인할 수 있다.
![1](https://user-images.githubusercontent.com/81352857/170822069-74735ca1-4189-4b1b-a4f9-f603f16e4c14.png)
