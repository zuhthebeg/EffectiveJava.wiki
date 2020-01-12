### Jim Cushing Three Rules for Effective Exception Handling

> Be specific, Throw Early, Catch Late의 3가지 원칙을 제시하고 있습니다.
>>  Throw Early, Catch Late는 말 그대로 Throw는 빨리하고 catch를 빨리 하는 것이 효과적인 예외처리라고 합니다.   
>> 만약 NullpointerException과 같은 unchecked Exception이 발생할 경우가 있다면 최대한 빨리 throw를 통해 어느 지점에서 발생했는지를 찾는 것이 좋고, 그렇지 않은 경우 checked exception이라면 callee에서는 최대한 수행을 하도록 하고 caller에서 예외처리를 이후에 해주는 것이 좋다는 뜻입니다.


### 13 Exceptional Exception Handling Techniques

> Checked Exception을 RuntimeException으로 감싸기,   
> throws 절에 RuntimeException이라도 선언해주기 등의 기법을 추천하고 있습니다.

### Gunjan Doshi의 Best Practices for Exception Handling

> Client code가 할 일이 있을 때는 checked, 없을 때는 unchecked.  
> progamming error에는 unchecked exception.   
> 적절한 캡슐화. 비지니스 layer에서 SqlException을 던지지 말것.

### Rob Walling의 Exception Handling에 관한 글 The Two Fundamental, No Frills, Square One Rules of Exception Handling
> 1. 에러메시지에 도움이 되는 정보를 더할 수 없다면, Exception을 잡지마라,  
> 2. Exception을 잡았으면 기록하라." 두가지 원칙을 제시하고 있습니다.

### Alan Griffiths의 Exceptional Java
> Exception 처리에 대한 전통적인 원칙이 캡슐화 저해, 정보손실, 정보 과적의 문제를 일으킨다고 이야기합니다.  
> public 메소드에서 던지는 Exception은 해당 패키지에 소속된 클래스일것,   
> 다른 패키지에서는 이를 부를 때를 Exception을 전파시키지 말고 그 패키지의 Exception으로 감쌀 것을 추천하고 있습니다.
