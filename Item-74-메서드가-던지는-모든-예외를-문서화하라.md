## Item 74 메서드가 던지는 모든 예외를 문서화하라

### 메서드를 올바르게 사용하려면, 메서드에 던져지는 예외애 대한 설명이 문서에 있어야 한다.

* checked exception 은 독립적으로 선언하고, 해당 예외가 발생하는 상황을 Javadoc @throws 태그를 이용해 정확하게 밝히자.
* unchecked exception은 메서드 선언부의 throws 뒤에 나열하진 않되, Javadoc @throws 태그를 사용해서 문서를 남기자.
* 한 클래스에 정의된 많은 메서드가 같은 이유로 같은 예외를 던진다면 클래스에 추가하자.
 > e.g) NullPointerException  
 > "이 클래스의 모든 메서드는 인수로 null이 넘어오면 NullPointerException을 던진다"  