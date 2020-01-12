# Ch. 10 예외
## 정의
> 프로그램이 실행될 때 발생할 수 있는 예외 대비한 코드를 작성하는 것
## 목적
> 프로그램의 비정상 적인 종료를 막고 정상적인 실행 상태를 유지하는 것

* Exception 부분은 Java로 API 설계와 코딩를 할 때 가장 고민이 많이 되는 부분 중 하나
* Java 아키텍트와 개발팀의 실력을 측정하는 좋은 방법은 그들이 만든 Exception 처리 코드를 보라는 말도 있음
> 코드가 깔끔해지고, 안정적인 프로그램이 됨 

## 프로그램 오류(Error)

프로그램이 예기치 못한 상황이나 원인에 의해 오작동하거나 비정상적으로 종료되는 경우  

1. 컴파일 에러  
  > 소스코드의 잘못된 문법 구문이나 오타, 잘못된 자료형 사용 등에 의해 컴파일 시점에 발생하는 에러  
  > 자바를 예로 들자면 .java 소스파일을 .class파일로 컴파일 하는 과정에서 발생

2. 런타임 에러  
  > 컴파일이 제대로 된 이후 프로그램이 실행 중 발생하는 에러  
  > 자바를 예로 들면 데이터를 입력하지 않았는데 해당 값을 문자열 연산을 한다면 발생하는 NullPointerException   

3. 논리적 에러  
  > 소스코드 레벨에서 발생하는 에러가 아닌 컴파일과 프로그램 실행상에도 문제가 없지만 개발자가 의도한 것과 다르게 동작하는 경우  
  > 예를 들어 반복분이 30회 돌아갈 것을 예상하고 개발한 반복문이 실수로 계산을 잘못하여 20회만 돌아가는 경우  


### 자바에서의 에러 
* 자바에서는 오류를 클래스로 관리하며 분류에 따라 크게 에러(Error)와 예외(Exception)로 나뉨    
* 예외는 다시 컴파일시 체크한다고 하여 Checked Exception과 Runtime Exception(Unchecked)로 나뉨  
* 에러와 예외 모두 Throwable을 상속 받음  

![Throwable](https://t1.daumcdn.net/cfile/tistory/99B3684D5A7C5E0235)

### Error
> 에러는 시스템에 문제가 생겼을 때 JVM이 발생시킴   
 프로그래머나 사용자가 수정할 수 없는 성격으로 코드 레벨에서 처리가 불가능  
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

### 예외처리 방식
![예외처리방식 ](http://www.nextree.co.kr/content/images/2016/09/exceptions3-1024x788-1.jpg)
1. 예외 복구
``` java
int try = 5;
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
2. 예외 처리 회피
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
3. 예외 전환 
``` java
catch(SQLException e) {
   ...
   throw DuplicateUserIdException();
}
```

