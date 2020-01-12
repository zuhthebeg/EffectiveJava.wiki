## Item 75 예외의 상세 메세지에 실패 관련 정보를 담으라 

* 예외때문에 프로그램이 죽으면, 시스템은 자동적으로 해당 예외의 stack trace를 출력한다.
* 이 때 stack trace 정보는 예외 객체의 클래스 이름과 상세 메시지(detail message)로 구성되어 있다.
* 오류 정보를 포착해 내기 위해서는, 이 상세메시지에 오류와 관계된 모든 인자와 필드의 값을 포함시켜야 한다. 
> ex) IndexOutOfBoundsException의 예외외 메세지에는 index의 lower bound, upper bound, index value가 포함되어야 한다.
* 상세메시지에 적절한 정보를 담는 한가지 방법은, 그 정보를 요구하는 생성자를 만드는 것이다. 다음과 같이.

``` java
/**
* Construct an IndexOutOfBoundsException.
*
* @param lowerBound the lowest legal index value.
* @param upperBound the highest legal index value plus one.
* @param index      the actual index value.
*/
public IndexOutOfBoundsException(int lowerBound, int upperBound, int index) {  
   // Generate a detail message that captures the failure
   super("Lower bound: "   + lowerBound +
         ", Upper bound: " + upperBound +
         ", Index: "       + index);
   // Save failure information for programmatic access
   this.lowerBound = lowerBound;
   this.upperBound = upperBound;
   this.index = index;                                    
}
```

* checked exception인 경우 detail message에 등장한 정보들에 대해 접근자 메서드를 제공해야 한다. 
> unchecked exception에 대해선 접근자 메서드를 제공하는 것이 그리 필요하진 않을 수 있지만, 갖춰두는 걸 권하기는 한다. (Item 70 참고)


### Rob Walling의 Exception Handling에 관한 글 The Two Fundamental, No Frills, Square One Rules of Exception Handling
> 1. 에러메시지에 도움이 되는 정보를 더할 수 없다면, Exception을 잡지마라,  
> 2. Exception을 잡았으면 기록하라." 두가지 원칙을 제시하고 있습니다.