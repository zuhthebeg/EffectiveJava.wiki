# Ch. 10 예외

![Throwable](https://t1.daumcdn.net/cfile/tistory/99B3684D5A7C5E0235)

### Error
> 에러는 시스템에 문제가 생겼을 때 발생  
 프로그래머나 사용자가 수정할 수 없는 성격으로 코드로 잡을 수 없는 상황이 많음  
 >> e.g) OutOfMemoryError, StackOverflowError 등


### Exception
> Exception(check 예외)  
 try, catch 로 묶거나 throw를 사용하여 명시적인 예외처리를 강제   
 코드 상에서 충분히 수정이 가능하고 대처가 가능한 예외  
 예외처리를 하지 않는다면 컴파일 에러 
 >> e.g) file input/output, DB 관련 코드 등   

> RuntimeException(uncheck 예외)  
런타임 예외는 일반적으로 시스템 장애나, 프로그램상의 오류에 사용하는 예외로 예외 처리를 강제하지 않음  
catch나 throws를 선언하지 않아도 컴파일 에러 X  

### 1. 예외 복구
``` java
int try = TRY_NUM;
while(try-- > 0) {
    try {
        // 시도
        return; // 성공 시 리턴
    }
    catch (Exception e) {
        // 로그, 에러 처리
    }
    finally {
        // 리소스 반납, 정리
    }
}
throw new RetryFailedException(); // 재시도 횟수 넘으면 예외 던짐
```
### 2. 예외 처리 회피
``` java
public void doit() throws Exception {
    // ..
}
```
``` java
public void doit() throws Exception {
    try {
        // ..
    } catch (Exception e) {
        throw e;
    }
}
```


## Item 69 예외는 진짜 예외 상황에만 사용하라. 
