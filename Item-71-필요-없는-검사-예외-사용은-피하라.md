## Item 71 필요 없는 검사 예외 사용은 피하라 

* Java 의 Exception 처리는 C++로부터 도입되었지만 checked exception은 Java만의 독특한 특징
* 컴파일러가 exception 처리를 강요하는 방식은 Java 이후에 설계된 언어인 C#이나 루비에도 채택되지 않음
* 즉 Java 이외의 다른 언어들의 Exception 처리 방식은 Java의 unchecked exception(Runtime Exception)과 동일한 방식
* Java의 초기에는 checked Exception을 사용하라고 권장했지만, 지금은 많은 반론이 제기되고 있음
* 극단적으로 Java언어에서 checked Exception 도입 자체가 실패라고 주장하는 사람도 많음 (Thinking in Java - Bruce Eckel)
* Spring framework의 아버지 Rod Johnson도 Checked Exception이 쓰여야 할 때도 있지만 그 것이 과도하게 선호되어 온 것은 지적

``` java
} catch(TheCheckedException e) {
       throw new AssertionError(); 
}

//or

} catch(TheCheckedException e) {
       e.printStackTrace();        
       System.exit(1);
}
```

### 사용하기 불편한 API (check Exception 남발) 
* 단하나의 검사 예외만 던진다면, 이 부분때문에 사용자는 try문을 추가해야하고,
* stream을 사용할 수 없음

``` java
   // 검사 예외를 던지는 메서드 - 리펙터링 전
   try {
       obj.someAction(args);
   } catch (Exception e) {
       ... 
   }
```

### check Exception 회피
* 옵셔널을 반환(item 55)
> 단점은 부가적인 정보를 담을 수 없음
* 비 검사 예외(Runtime Exception) 2개로 쪼개어 예외 반환 여부를 boolean으로 반환
> 단점은 상태 검사 메서드와 동일(item 69), 동시성 문제와 중복 수행 문제로 성능상 손해 발생 가능 