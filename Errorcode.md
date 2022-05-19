## 문제 인식
백엔드 개발자의 성향에 따라 어떤 사람은 IllegalArgumentException을 사용하고, 어떤 사람은 IllegalStateException을 사용
같은 상황임에도 다른 에러 메세지 출력, 다른 Http status 코드를 반환하고 있어 
예외처리에 대한 규칙을 만들 필요성을 느낌.

## 문제 해결
1. 예외 상황 정리

 - 우선 현재 작성한 모든 예외 상황을 한 곳에서 정리를 하였습니다.

<img width="757" alt="image" src="https://user-images.githubusercontent.com/47101085/169274584-6f1bf38d-f31c-4698-a1b0-cf7aed27f9fb.png">

---
2. 예외 처리 규칙 설정
 - 예외 상황을 모두 같이 살펴본 뒤 상황에 맞는 에러 메세지와, Custom error code, HttpStatusCode 등을 정리하였습니다.
 - 회원 가입, 로그인과 관련된 에러 코드는 U로 시작하도록,
 - 게시글과 관련된 에러코드는 P로 시작하도록
 - 채팅과 관련된 에러코드는 C로 시작하도록 규칙을 정하였습니다.

 - 최대한 5XX 으로 시작하는 에러는 클라이언트가 확인할 수 없도록
 - 다양한 예외상황에도 대처할 수 있도록 하였습니다.
 - 예외를 한 곳에서 관리하기 위해서 CustomException 클래스를 생성하였습니다.


    @Getter
    @AllArgsConstructor
    public enum ErrorCode {

    //USER
    NOT_FOUND_USER(HttpStatus.NOT_FOUND.value(), "U001", "해당 유저를 찾을 수 없습니다."),
    NOT_FOUND_RECOMMENDER(HttpStatus.NOT_FOUND.value(), "U002", "해당 추천인을 찾을 수 없습니다."),
    CANNOT_RECOMMEND_YOURSELF(HttpStatus.BAD_REQUEST.value(), "U003","자신의 닉네임은 적을 수 없습니다."),

    ...

    private final int httpStatus;
    private final String code;
    private final String message;

    }

3. 예외 규칙 코드 적용
 - CustomeException 클래스는 ErrorCode를 필드 변수로 갖도록 설정하였습니다.


    @Getter
    @AllArgsConstructor
    public class CustomException extends RuntimeException{
        private final ErrorCode errorCode;
    }



 - 사용방법은 아래와 같습니다.


    throw new CustomException(ONLY_CAN_DELETE_POST_WRITER);


 - 모든 Controller와 Service에서 발생하는 에러를 한곳에서 처리할 수 있도록
 - RestControllerAcvide Annotation을 이용하여 관리를 하고 있습니다.

    @RestControllerAdvice
    public class ExceptionHandling{

        @ExceptionHandler(value = { CustomException.class })
        protected ResponseEntity<ErrorResponse> handleCustomException(CustomException e) {
            return ErrorResponse.toResponseEntity(e.getErrorCode());
        }
    }


 - 예외가 발생했을 시 최종적으로 프론트에게는 3개의 변수를 전달하고 있습니다.
 - httpstatus code, custom error code, error message

    @Getter
    @Builder
    public class ErrorResponse {
    private final int status;
    private final String code;
    private final String message;

    public static ResponseEntity<ErrorResponse> toResponseEntity(ErrorCode errorCode) {
        return ResponseEntity
                .status(errorCode.getHttpStatus())
                .body(ErrorResponse.builder()
                        .status(errorCode.getHttpStatus())
                        .code(errorCode.getCode())
                        .message(errorCode.getMessage())
                        .build()
                );
        }
    }


예외 처리를 한 곳에서 관리하고, 에러 메세지를 체계화 하였습니다.
에러가 발생했을 시 어떤 상황에서 에러가 발생했는지 더욱 직관적으로 알 수 있게 되어
유지 보수를 더욱 쉽게 할 수 있다는 장점도 부가적인 효과로 얻게 되었습니다.




