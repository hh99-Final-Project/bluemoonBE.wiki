# 1️⃣ JWT 도입 이유
1. 세션방식의 로그인의 경우 서버에 별도의 저장소가 필요하다. 이는 불필요한 리소스의 사용으로 이어진다.

2. 로그인 시 사용자의 최소한의 정보를 토큰으로 만들어 발급하면 api호출 시 토큰을 통해 손쉽게 사용자의 정보를 확인 할 수 있다.

3. nignx를 사용하고 있는데 서버가 여러대로 확장될 가능성이 있다. 이때도 JWT 인증방식을 이용하면 손쉽게 확장 할 수 있다.


# 2️⃣ JWT의 단점
1. Self-contatined. 사용자의 정보를 토큰 자체에 담고 있기 때문에 위험하다는 단점이 있다. 

2. 토큰이 탈취당할 경우 서버측에서는 알 수 있는 방법이 없다. 유효한 토큰만 같이 보내면 무조건 api 호출을 해줘야한다.

3. 토큰을 통해 로그인한 유저를 판별하기 때문에 비 로그인 사용자를 위한 api를 만들려면 별로의 처리 과정이 필요하다. 예를 들어 토큰이 없는 경우에는 시큐리티의 검증과정 자체를 패스해야 하기 때문에 **JwtAuthFilter**에서 **skipPath**에 해당 api를 등록해야 한다.
```java
private JwtAuthFilter jwtFilter() throws Exception{
   skipPathList.add("GET,/api/test");
}
````
4. 위의 경우 해당 api는 로그인을 한 유저가 토큰을 넣어 보내도 작동하지 않게 된다.


# 3️⃣ 해결방법
1. 토큰 자체에 유저에 대한 정보를 최소한으로 담아 유저 정보를 보호한다. 토큰을 짧게 만들면 그에 따른 리소스도 줄어들기 때문에 일석이조의 효과가 있다. ✅ 

2. 임시적인 방법으로 해당 유저에 대한 토큰을 발급할 때 해당 유저 정보와 함께 현재 발급한 토큰을 DB에 저장했다. 이를 통해 중복로그인을 막아주었다. 
가령 해당 유저가 컴퓨터로 로그인을 하고, 후에 모바일에서 로그인을 하면 서로다른 2개의 토큰이 한개의 아이디에서 유효하게 된다. 이를 막기위해 하나의 계정에는 한개의 유효토큰만 가지도록 해당 유저가 api호출을 했을 때 DB에 저장된 토큰과 현재 api호출 시 동봉한 토큰을 비교해 토큰이 다르다면 요청을 거절하게 로직을 설정했다. ✅

3. 그러나 위의 방법은 임시방편에 불과하다. DB에 토큰을 저장해 매번 api호출시마다 검증을 위한 자원소모가 발생하기 때문이다. 🏁 

4. 비로그인 유저에게 일부 api를 허용하는 경우 해당 api를 일반 유저에게 사용할 수 없는 문제는 api를 분리하는 방법으로 간단하게 해결했다. 같은 코드를 중복해서 사용한다는 단점이 있지만 앞으로의 확장성을 고려했을 때 해당 조치가 가장 적합한 것으로 판단되었다. ✅
<details>
<summary>비로그인 사용자 api</summary>

    @GetMapping("/api/posts/anonymous")
    public MainPostForAnonymousResponseDto getMainPost() {
        return postService.getMainPost();
    }
</details>
<details>
<summary>로그인 사용자 api</summary>

    @GetMapping("/api/myposts/{pageId}")
    public List<PostMyPageResponseDto> getMyPost(
                   @PathVariable Integer pageId, 
                   @AuthenticationPrincipal UserDetailsImpl userDetails
                   ) {
        pageId -= 1;
        return postService.findOneMyPage(pageId, userDetails.getUser());
    }
</details>

# 4️⃣ 향후 개선 방향
1. refresh 토큰을 만들어 보안을 더욱 강화하는 방법을 사용한다.

2. 토큰을 DB에 저장하는 대신 redis에 저장해 서버의 부하를 줄이는 방법을 고려한다.

