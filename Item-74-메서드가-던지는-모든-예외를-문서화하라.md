## Item 74 메서드가 던지는 모든 예외를 문서화하라

### 메서드를 올바르게 사용하려면, 메서드에 던져지는 예외애 대한 설명이 문서에 있어야 한다.

* checked exception 은 독립적으로 선언하고, 해당 예외가 발생하는 상황을 Javadoc @throws 태그를 이용해 정확하게 밝히자.

* unchecked exception은 메서드 선언부의 throws 뒤에 나열하진 않되, Javadoc @throws 태그를 사용해서 문서를 남기자.
 > Map.java
``` java
    /**
     * Associates the specified value with the specified key in this map
     * (optional operation).  If the map previously contained a mapping for
     * the key, the old value is replaced by the specified value.  (A map
     * <tt>m</tt> is said to contain a mapping for a key <tt>k</tt> if and only
     * if {@link #containsKey(Object) m.containsKey(k)} would return
     * <tt>true</tt>.)
     *
     * @param key key with which the specified value is to be associated
     * @param value value to be associated with the specified key
     * @return the previous value associated with <tt>key</tt>, or
     *         <tt>null</tt> if there was no mapping for <tt>key</tt>.
     *         (A <tt>null</tt> return can also indicate that the map
     *         previously associated <tt>null</tt> with <tt>key</tt>,
     *         if the implementation supports <tt>null</tt> values.)
     * @throws UnsupportedOperationException if the <tt>put</tt> operation
     *         is not supported by this map
     * @throws ClassCastException if the class of the specified key or value
     *         prevents it from being stored in this map
     * @throws NullPointerException if the specified key or value is null
     *         and this map does not permit null keys or values
     * @throws IllegalArgumentException if some property of the specified key
     *         or value prevents it from being stored in this map
     */
    V put(K key, V value);

```
* 한 클래스에 정의된 많은 메서드가 같은 이유로 같은 예외를 던진다면 클래스에 추가하자.
 > e.g) NullPointerException  
 > "이 클래스의 모든 메서드는 인수로 null이 넘어오면 NullPointerException을 던진다"  