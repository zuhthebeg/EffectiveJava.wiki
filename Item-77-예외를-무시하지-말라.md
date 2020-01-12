## Item 77 예외를 무시하지 말라 

``` java
// Empty catch block ignores exception - Highly suspect!
try {  
 ...
} catch (SomeException e) {
}
```

* 위와 같이 절대 하지 말아라. (catch블록을 비워두지 말아라!)
* 적어도 catch 블록 안에는 예외를 무시해도 괜찮은 이유라도 주석으로 남겨둬야 한다.