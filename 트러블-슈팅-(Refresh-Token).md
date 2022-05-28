# 도입 이유
> access token토큰만 보내면 토큰이 탈취 되었을 때 유저의 정보가 노출됨
# 문제 상황
> access token만 보냈을 때에는 액세스 토큰의 유효 기간이 길어, 긴 시간동안 유저의 정보가 노출될 위험이 있음
# 해결 방안
> refresh 토큰을 도입하여 보안을 강화
>
> 액세스 토큰의 유효기간을 짧게 하면 액세스 토큰이 탈취 되더라도 짧은 기간 동안만 유효함.
>
> 토큰을 탈취한 사람은 리프레쉬 토큰을 가지고 있지 않아 액세스 토큰을 재발급 할 수 없으므로 유저의 정보를 보호할 수 있음 
# 의견 조율
> * access token을 재발급 할 시  refresh token을 RequestBody가 아닌 RequestHeader로 받기 
> * 보안을 위해 access token의 유효기간은 30분으로 줄이고,  refresh token에는 유저의 Id(PK)값 만 저장
# 의견 결정
> #### 1. 로그인 시  refresh token과 access token을 같이 헤더에 담아 보낸 뒤 후  refresh token은 DB(redis)에 저장. 
> #### 2. access token이 만료되었을 시 클라이언트에서 헤더에  refresh token을 보내면 DB에 저장된 토큰과 비교 후 access token을 재발급. 
> #### 3.  refresh token이 만료되면 재 로그인.
