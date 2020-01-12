## Item 77 예외를 무시하지 말라 

### 예외 처리 회피
``` java
// Empty catch block ignores exception - Highly suspect!
try {  
 ...
} catch (SomeException e) { // catch에서 아무것도 하지 않음 
}
```

``` java
public void doit() throws Exception {
    try {
        // ..
    } catch (Exception e) { // 호출자에게 그대로 넘겨버림 
        throw e;
    }
}
```
* 위와 같이 절대 하지 말아라. (catch블록을 비워두지 말아라!)
* 적어도 catch 블록 안에는 예외를 무시해도 괜찮은 이유라도 주석으로 남겨둬야 한다.

### Bruce Eckel의 견해(Thinking in Java의 저자): Does Java need Checked Exceptions?
> Error report 방식을 통일했다는 점에서는 의미가 있지만, 오히려 개발자들이 Exception을 그냥 삼키는 코드를 많이 짜게 하는 결과가 생겼다고 지적합니다.