## Item 76 가능한 한 실패 원자적으로 만들라 

### 실패 원자성
* 메서드 호출이 정상적으로 처리되지 못한 객체의 상태는 메서드 호출 전 상태와 동일해야 한다. 
> 이 속성을 만족하는 메서드는 실패 원자성을 갖추었다고 한다.
### 실패 원자성을 달성하는 방법
1. 변경불가능 객체로 설계(Item 17)  
> 객체의 상태를 변경하는 메서드를 제공하지 않는다.  
> 클래스를 확장할 수 없도록 한다.  
> 모든 필드를 final로 선언한다.  
> 모든 필드를 private로 선언한다.  
> 자신 외에는 내부의 가변 컴포넌트에 접근할 수 없도록 한다.  

2. 실제 연산을 수행하기 전에 인자 유효성을 검사한다.

``` java
public Object pop() {  
   if (size == 0)
       throw new EmptyStackException();
   Object result = elements[--size];
   elements[size] = null; // Eliminate obsolete reference
   return result;
}
```
3. 실패 가능성이 있는 코드를 전부 객체 상태를 바꾸는 코드 앞에 배치한다.
>  ex) TreeMap에 기존 원소들과 비교 불가한 원소를 넣으려고 하면, 트리를 변경하기 전에 ClassCastException을 발생시킨다.
``` java
        Map<Object, Integer> tm = new TreeMap<>();
        tm.put("1", 1);
        tm.put("2", 2);
        tm.put("3", 3);
        tm.put(4,4);
...
    private transient Entry<K,V> root;
    public V put(K key, V value) {
        Entry<K,V> t = root;
        if (t == null) {
            compare(key, key); // type (and possibly null) check

            root = new Entry<>(key, value, null);
            size = 1;
            modCount++;
            return null;
        }
        int cmp;
        Entry<K,V> parent;
        // split comparator and comparable paths
        Comparator<? super K> cpr = comparator;
        if (cpr != null) {
            do {
                parent = t;
                cmp = cpr.compare(key, t.key);
                if (cmp < 0)
                    t = t.left;
                else if (cmp > 0)
                    t = t.right;
                else
                    return t.setValue(value);
            } while (t != null);
        }
        else {
            if (key == null)
                throw new NullPointerException();
            @SuppressWarnings("unchecked")
                Comparable<? super K> k = (Comparable<? super K>) key;
            do {
                parent = t;
                cmp = k.compareTo(t.key);  // << ClassCastException 발생 
                if (cmp < 0)
                    t = t.left;
                else if (cmp > 0)
                    t = t.right;
                else
                    return t.setValue(value);
            } while (t != null);
...

Exception in thread "main" java.lang.ClassCastException: java.lang.String cannot be cast to java.lang.Integer
	at java.lang.Integer.compareTo(Integer.java:52)
	at java.util.TreeMap.put(TreeMap.java:568)
	at ch10.Exception.item76.Code76.main(Code76.java:26)

```
4. 사용빈도가 낮지만, 연산 수행 도중에 발생하는 오류를 가로채는 복구코드를 작성하는 방법도 있다. 디스크 기반의 지속성(durable) 자료구조에 주로 사용된다.
> DB? File?
5. 임시 복사본 이용
> TreeMap객체의 임시 복사본상에서 필요한 연산을 수행하고, 연산이 끝난 다음에 임시 복사본의 내용으로 객체를 바꾸는 방법도 있다.

### 언제나 실패 원자성을 보장해야 하나?
* 언제나 달성할 순 없다. 같은 객체를 여러 스레드가 적절한 동기화 없이 동시에 변경하면, 객체 상태의 일관성은 깨질 수 있다. 
 > ConcurrentModificationException이 발생한 뒤에는 객체 상태는 망가져 있으리라 보는 것이 좋다.
* 예외와 달리 오류는 복구 불가능하며, 굳이 실패 원자성을 보존할 필요 없다.
* 실패 원자성을 지키지 않는 메서드의 경우, 객체 상태가 어떻게 변하는지 API문서에 명확하게 서술해야 한다.