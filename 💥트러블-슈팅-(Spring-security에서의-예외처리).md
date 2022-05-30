## 1. 도입 이유

토큰이 만료된 경우 스프링 시큐리티에서 다음 api를 호출하지 못하도록 방지하기 위함

## 2. 문제 상황

스프링 시큐리티에서는 @RestControllerAdvice 를 이용한 에러 처리가 불가능함.

## 3. 해결 방안

1안 ) throw new IllegalArgumentException()을 이용하여 다음 api 호출을 방지.
```
throw new IllegalArgumentException("만료된 토큰입니다.");
```

2안 ) reponsebody에 에러 정보를 담아 프론트에게 반환.
```
ObjectMapper mapper = new ObjectMapper();
response.setContentType("application/json");
response.setCharacterEncoding("utf-8"); 
Exception exception = new Exception();
exception.setHttpStatus(HttpStatus.BAD_REQUEST);
exception.setErrorMessage(errorMessage);
String result = mapper.writeValueAsString(exception);
response.getWriter().print(result);
```

## 4. 의견 결정
front 구성원에서 토큰이 만료되었다는 정보를 확인할 수 있는 Response 값이 필요함
1안은 서버에서만 예외로 처리되며 front에서는 500에러만 확인되기 때문에 어떠한 에러가 발생했는지 확인이 불가능함.
추가적으로 에러처리는 일관되게 처리하기 위해서라도 @RestControllerAdvice의 결과값과 동일한 형태의 값을 ResponseBody에 저장한 후 프론트에게 전달하기로 결정함

