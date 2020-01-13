## Item 70 복구할 수 있는 상황에서는 검사 예외를, 프로그래밍 오류에는 런타임 예외를 사용하라

![throwable](http://www.c-jump.com/bcc/c257c/Week05/const_images/throwable_hierarchy.png)

### throwable
* 검사 throwable 
> checked Exception  
* 비검사 throwable  
> Runtime Exception  
> Error

### 사용 기본 규칙
* 호출자가 복구가 가능할 것이라고 판단시 > 검사 예외
> 예외를 catch로 잡아 처리하거나 바깥으로 전파해야함   
> 복구에 필요한 정보를 알려주는 메서드를 제공하는 것이 좋음 

* 그외에 불확실한 경우 > 런타임 예외
> unchecked error, unchecked exception (runtime exception)의 동작방식은 같다.   
> catch로 처리할 필요가 없으며, 일반적으로 처리하지 않아도 된다.     
> 대부분 전제조건 위배, 자원 부족, 불변식 깨짐 등 더이상 수행이 불가능 할때   
>> 즉 프로그램이 런타임 예외나 에러를 던진다는 것은 복구가 불가능한 상황에 직면했다는 뜻으로, 더 진행해 봐야 득보다 실이 더 크다는 뜻이다.  

> 런타임 예외는 반드시 RuntimeException의 하위 클래스여야 한다.

### 주의사항
* Error 클래스를 상속해 하위 클래스를 만들지 말라. (업계 규약)
* Error는 AssertionError를 제외하고 throw문으로 직접 던지지 말라.
* 비검사도 검사도 아닌 throwable은 정의하지 말자.


### Gunjan Doshi의 Best Practices for Exception Handling

> Client code가 할 일이 있을 때는 checked, 없을 때는 unchecked.  
> progamming error에는 unchecked exception.   
> 적절한 캡슐화. 비지니스 layer에서 SqlException을 던지지 말것.