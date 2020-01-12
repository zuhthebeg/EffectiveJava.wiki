## Item 73 추상화 수준에 맞는 예외를 던져라

### 상위 계층에서는 하위 계층에서 발생하는 예외를 받아서 상위 계층 추상화 수준에 맞는 예외로 바꿔 던져야 한다.

* 그렇지 않으면 메서드가 하는 일과 뚜렷한 관련성이 없는 예외가 발생할 수 있다.
* 추상화 수준이 높은 API가 구현 세부사항으로 오염되는 일까지 벌어진다.
* 다음번 릴리즈에 상위 계층 구현이 바뀌면 해당 계층에서 발생하는 예외도 바뀔 것이고, 결국 클라이언트 프로그램이 깨질 가능성이 높아진다.

### 예외 번역 
> 상위 계층에서 저수준 예외를 잡아 자신의 추상화수준에 맞는 예외로 바꿔 던지는 것 
``` java
// 예외 번역
   try {
       // Use lower-level abstraction to do our bidding
       ...
   } catch(LowerLevelException e) {
       throw new HigherLevelException(...);
   }
```
### 예외 번역 예시 (AbstractSequentialList)
``` java 
/**
* Returns the element at the specified position in this list. 
* @throws IndexOutOfBoundsException if the index is out of range 
* ({@code index < 0 || index >= size()}).
*/
   public E get(int index) {
       ListIterator<E> i = listIterator(index);
       try {
           return i.next();
       } catch(NoSuchElementException e) {
           throw new IndexOutOfBoundsException("Index: " + index);
       }
}
```


### 예외 연결
> 예외 변역시 문제의 근본 원인인 저수준 예외를 고수준 예외에 실어 보내는 방식  
> 예외 연결을 이용하면 접근자 메서드(Throwable.getCause)를 이용해 해당정보를 꺼낼 수 있다.
``` java
// Exception Chaining
   try {
       ...  // Use lower-level abstraction to do our bidding
} catch (LowerLevelException cause) { throw new HigherLevelException(cause);
}

// Exception with chaining-aware constructor
   class HigherLevelException extends Exception {
       HigherLevelException(Throwable cause) {
           super(cause);
       }
}
```
 > IllegalThreadStateException.java
``` java
/**
 * Thrown to indicate that a thread is not in an appropriate state
 * for the requested operation. See, for example, the
 * <code>suspend</code> and <code>resume</code> methods in class
 * <code>Thread</code>.
 *
 * @author  unascribed
 * @see     java.lang.Thread#resume()
 * @see     java.lang.Thread#suspend()
 * @since   JDK1.0
 */
public class IllegalThreadStateException extends IllegalArgumentException {
    private static final long serialVersionUID = -7626246362397460174L;

    /**
     * Constructs an <code>IllegalThreadStateException</code> with no
     * detail message.
     */
    public IllegalThreadStateException() {
        super();
    }

    /**
     * Constructs an <code>IllegalThreadStateException</code> with the
     * specified detail message.
     *
     * @param   s   the detail message.
     */
    public IllegalThreadStateException(String s) {
        super(s);
    }
}
```
### 예외 번역은 예외 전파를 무작정 하는것 보단 나은 방법이지만, 남용하면 곤란하다.
* 가능하다면 하위계층에서 예외가 생기지 않도록 하는 게 제일 좋다. 
 > 하위 계층 메서드에 인자를 전달하기 전에 인자의 유효성을 미리 검사하는 것도 한 방법이다.
* 하위 계층에서 생기는 문제를 상위 계층 메서드 호출자로부터 격리시키는 것도 생각해보라. 
 > 하위 계층에서 발생하는 예외를 어떤식으로 처리해버리는 것.   
 > 이래야 하는 상황이라면, 로그를 남겨 최종사용자에겐 문제를 감추지만 관리자는 나중에 분석할 수 있도록 하는 게 좋다.