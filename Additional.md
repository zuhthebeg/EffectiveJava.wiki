## Spring에서 @ControllerAdvice, @ExceptionHandler를 이용한 예외처리 분리
> 여러 예외 처리들을 적용하다보면 코드가 엄청나게 복잡해진다.  
> 이로인해 비즈니스 로직에 집중하기 어렵고, 비즈니스 로직과 관련된 코드보다 예외 처리를 위한 코드가 더 많아지는 경우도 생긴다.
>> Spring에선 이런 문제를 조금이라도 개선하기 위해 @ExceptionHandler와 @ControllerAdvice를 사용한다. 

### @ExceptionHandler
> @ExceptionHandler같은 경우는 @Controller, @RestController가 적용된 Bean내에서 발생하는 예외를 잡아서 하나의 메서드에서 처리해주는 기능을 한다.
``` java
@RestController 
public class MyRestController { 
   ... 
   ... 
   @ExceptionHandler(NullPointerException.class) 
   public Object nullex(Exception e) { 
      System.err.println(e.getClass()); 
      return "myService"; 
   } 
}

```
### @ControllerAdvice
> @ExceptionHandler가 하나의 클래스에 대한 것이라면, @ControllerAdvice는 모든 @Controller   
> 즉, 전역에서 발생할 수 있는 예외를 잡아 처리해주는 annotation이다.  
>> @RestControllerAdvice는 @RestController에서 발생한 Exception만 캐치  
>> @ControllerAdvice는 @Controller에서 발생한 Exception만 캐치  

```java
@RestControllerAdvice
public class MyAdvice {
    @ExceptionHandler(CustomException.class)
    public String custom() {
        return "hello custom";
    }
}
```

## 그외 checked Exception에 관련된 내용들 

### Jim Cushing Three Rules for Effective Exception Handling

> Be specific, Throw Early, Catch Late의 3가지 원칙을 제시하고 있습니다.
>>  Throw Early, Catch Late는 말 그대로 Throw는 빨리하고 catch를 빨리 하는 것이 효과적인 예외처리라고 합니다.   
>> 만약 NullpointerException과 같은 unchecked Exception이 발생할 경우가 있다면 최대한 빨리 throw를 통해 어느 지점에서 발생했는지를 찾는 것이 좋고, 그렇지 않은 경우 checked exception이라면 callee에서는 최대한 수행을 하도록 하고 caller에서 예외처리를 이후에 해주는 것이 좋다는 뜻입니다.


### 13 Exceptional Exception Handling Techniques

> Checked Exception을 RuntimeException으로 감싸기,   
> throws 절에 RuntimeException이라도 선언해주기 등의 기법을 추천하고 있습니다.

### Rob Walling의 Exception Handling에 관한 글 The Two Fundamental, No Frills, Square One Rules of Exception Handling
> 1. 에러메시지에 도움이 되는 정보를 더할 수 없다면, Exception을 잡지마라,  
> 2. Exception을 잡았으면 기록하라." 두가지 원칙을 제시하고 있습니다.

### Alan Griffiths의 Exceptional Java
> Exception 처리에 대한 전통적인 원칙이 캡슐화 저해, 정보손실, 정보 과적의 문제를 일으킨다고 이야기합니다.  
> public 메소드에서 던지는 Exception은 해당 패키지에 소속된 클래스일것,   
> 다른 패키지에서는 이를 부를 때를 Exception을 전파시키지 말고 그 패키지의 Exception으로 감쌀 것을 추천하고 있습니다.


### Rod Waldhoff의 글 : Java’s checked exceptions were a mistake

> Java의 Exception Handling은 실패한 실험이라고 주장하는 내용입니다.   
> Checked Exception방식은 일부 low level에서만 의미가 있다고 말합니다.

### Bruce Eckel의 견해(Thinking in Java의 저자): Does Java need Checked Exceptions?
> Error report 방식을 통일했다는 점에서는 의미가 있지만, 오히려 개발자들이 Exception을 그냥 삼키는 코드를 많이 짜게 하는 결과가 생겼다고 지적합니다.