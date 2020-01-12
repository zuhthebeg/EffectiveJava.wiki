## Item 71 필요 없는 검사 예외 사용은 피하라 

* Java 의 Exception 처리는 C++로부터 도입되었지만 checked exception은 Java만의 독특한 특징
* 컴파일러가 exception을 꼭 처리해라고 강요하는 이와 같은 방식은 Java 이후에 설계된 언어인 C#이나 루비에도 채택되지 않음
* 즉 Java 이외의 다른 언어들의 Exception 처리 방식은 Java의 unchecked exception과 동일한 방식
* Java의 초기에는 checked Exception을 사용하라고 권장했지만, 지금은 많은 반론이 제기되고 있음
* 극단적으로 Java언어에서checked Exception 도입 자체가 실패라고 주장하는 사람도 많음 (Thinking in Java - Bruce Eckel)

