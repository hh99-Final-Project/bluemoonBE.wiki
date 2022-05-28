## 도입 이유
> access token만 보내면 토큰이 탈취 되었을 때 유저의 정보가 노출됨
## 문제 상황
> access token의 유효 기간이 길어, 긴 시간 동안 유저의 정보가 노출될 위험이 있음
## 해결 방안
> refresh token을 도입하여 보안을 강화
>
> access token의 유효 기간을 짧게 하면 access token이 탈취 되더라도 짧은 기간 동안만 유효함.
>
> 토큰을 탈취한 사람은 refresh token을 가지고 있지 않아 액세스 토큰을 재발급 할 수 없으므로 유저의 정보를 보호할 수 있음 
## 의견 조율
> * access token을 재발급 할 시  refresh token을 RequestBody가 아닌 RequestHeader로 받기 
```Java
 //리프레쉬 토큰 검증
    @PostMapping("/api/refresh")
    public ResponseEntity loginByRefreshToken(@RequestHeader("RefreshToken") String refreshToken){
        return userService.updateAccessToken(refreshToken.substring(7));
    }
```
> * 보안을 위해 access token의 유효 기간은 30분으로 줄이고,  refresh token에는 유저의 Id(PK)값 만 저장
```Java
 //액세스토큰 생성
    public static String generateAccessToken(UserDetailsImpl userDetails) {
        String token = null;
        try {
            token = JWT.create()
                    .withIssuer("sparta")
                    .withClaim(CLAIM_USER_NAME, userDetails.getUsername())
                    .withClaim(CLAIM_NICKNAME, userDetails.getUser().getNickname())
                    .withClaim(CLAIM_USER_ID, userDetails.getUser().getId())
                    // 토큰 만료 일시 = 현재 시간 + 토큰 유효기간)
                    .withClaim(CLAIM_EXPIRED_DATE, new Date(System.currentTimeMillis() + JWT_TOKEN_VALID_MILLI_SEC))
                    .sign(generateAlgorithm());

        } catch (Exception e) {

        }
        System.out.println(token);
        return token;
    }


    //리프레시토큰 생성
    public static String generaterefreshToken(UserDetailsImpl userDetails) {
        String refreshToken = null;
        try {
            refreshToken = JWT.create()
                    .withIssuer("sparta")
                    .withClaim(CLAIM_USER_ID, userDetails.getUser().getId())
                    // 토큰 만료 일시 = 현재 시간 + 토큰 유효기간)
                    .withClaim(CLAIM_EXPIRED_DATE, new Date(System.currentTimeMillis() + REFRESH_TOKEN_VALID_MILLI_SEC))
                    .sign(generateAlgorithm());

        } catch (Exception e) {

        }
        System.out.println(refreshToken);
        return refreshToken;
    }
```
## 의견 결정
> 1. 로그인 시  refresh token과 access token을 같이 헤더에 담아 보낸 뒤 후  refresh token은 DB(redis)에 저장.
> 2. access token이 만료되었을 시 클라이언트에서 헤더에  refresh token을 보내면 DB에 저장된 토큰과 비교 후 access token을 재발급. 
> 3. refresh token이 만료되면 재 로그인.
```Java
// Token 생성
        final String token = JwtTokenUtils.generateAccessToken(userDetails);
        final String refreshToken = JwtTokenUtils.generaterefreshToken(userDetails);
        System.out.println("token = " + token);

        userRepository.save(kakaoUser);
        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization","Bearer "+token);
        headers.set("RefreshToken","Bearer "+refreshToken);

        //redis에저장
        refreshRedisService.setValues(refreshToken,String.valueOf(kakaoUser.getId()));

        return ResponseEntity.ok()
            .headers(headers)
            .body(new SocialLoginResponseDto(kakaoUser));
``` 