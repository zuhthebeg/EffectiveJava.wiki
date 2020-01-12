
## Item 69 예외는 진짜 예외 상황에만 사용하라


### 예외를 완전히 잘못 사용한 예

``` java
        // 1. 비정상적인 방법 
        try {   // try catch문 안에서는 JVM의 최적화가 제한됨
            int i=0;
            while(true) {
                range[i++].climb();
            }
        } catch (ArrayIndexOutOfBoundsException e) { // 예외는 예외에 사용해야함
            // 예외로 프로그램을 종료시킴
        }

        // 2. 정상적인 방법 
        for (Mountain m : range) { // 배열순회시 JVM이 적절히 중복검사에 대한 최적화를 진행함
            m.climb();
        }

```
### 왜 위와 같이 이렇게 짰을까?
 * 나름대로 성능을 개선하려함 
 * 배열 경계 체크를 배열접근시마다 JVM도 검사하기때문에, 반복문에서 경계 체크를 없애면 성능이 향상될거란 잘못된 추론 때문

### 이 추론의 세가지 오류
 1. 예외는 예외적 상황에 고안된 것이라 JVM 구현자 입장에선 명확한 검사만큼 빠르게 만들 이유가 없다.
 2. try-catch 안에 넣어둔 코드에는 최신 JVM이 사용하는 최적화 기법의 일부가 적용되지 않는다.
 3. 배열을 순회하는 표준숙어(for문)는 경계 체크가 무조건 중복 되지는 않는다. 최신 JVM은 그런 부분도 최적화해 없앤다.

### 위와 같은 코드의 문제점
 1. 의도와 반대로 성능이 더 안좋다.
 2. 코드의 원래 목적을 흐린다(가독성, 유지보수 낮춤)
 3. 올바른 동작을 보장할 수 없다. 관련 없는 버그 때문에 순환문이 조용히 종료되면 버그의 존재는 감춰지므로 디버깅이 어려워진다.

### 따라서 예외는 예외적 상황에만
 * 예외는 흐름제어에 이용하면 안된다.
 * 표준 관용구대로 코딩하는 것이 낫다. 더 좋은 성능을 내려고 과하게 머리를 쓸 필요가 없다. (Item 67 최적화는 신중히 하라)
 * 잘 설계된 API는 클라이언트에게 흐름제어의 일부로 예외를 사용하게 하지 않는다.


### API가 특정 상태에서 호출되는 상태 의존적인 메서드를 제공한다면
``` java
        // 상태 검사 메서드 hasNext()
        for (Iterator<Mountain> m = Arrays.stream(Mountain.values()).iterator(); m.hasNext();) { 
            Mountain mm = m.next(); // 상태의존적 메서드 next()
            mm.climb();
        }
```

* 상태 종속적 메서드 : 특정한 예측 불가능 조건이 만족될 때만 호출할 수 있는 메서드
* 상태 검사 메서드 : 상태 종속적 메서드가 호출이 가능한지 확인 할 수 있는 메서드
### 상태검사 메서드를 제공하기 싫다면
``` java
      
        final List<Mountain> mountains = Arrays.stream(Mountain.values()).collect(Collectors.toList());
        for(int i=0; i<6; i++) {
            Optional<Mountain> m = getAsOptional(mountains, i);
            m.ifPresent(Mountain::climb);
        }
    // Optional 반환
    public static <T> Optional<T> getAsOptional(List<T> list, int index) {
        try {
            return Optional.of(list.get(index));
        } catch (IndexOutOfBoundsException e) {
            return Optional.empty();
        }
    }
```
* optional이나 null같은 특이값(distinguished value)이 반환되도록 구현하는 방법도 있음
* 외부적인 동기화 메커니즘 없이 병렬적으로 사용될 수 있는 객체거나, 외부적 요인으로 상태변화가 일어날 수 있는 객체라면 반드시 이 방식으로 구현해야 함. (상태 검사 메서드를 호출하고 상태 종속적 메서드를 호출하는 사이 시간에 상태가 변할 수 있기 때문)
* 하지만 그외의 경우에는 상태검사 메서드를 두는 것이 가독성과 API 오용 탐지가 쉽기 때문에 좋음

### if문 대신 try를 사용한다?
``` java
   // null 체크 
   if( arg[0] == null ) return false;
   else return arg[0].someMethod();
   // if대신 try
   try {
      arg[0].someMethod();
   } catch (NullPointException e) {
      return false;
   }
```
 * Java 6 이하 버전에서는 try-catch 내부에 있는 로직을 JIT 컴파일러가 자동으로 최적화하지 않음
 * try-catch 블록을 사용하는 것이 if문을 사용하는것보다 오버헤드가 더 큼
 > try 문법 만으로는 런타임시에 오버헤드가 발생하지는 않지만, 
 >> 만약 예외가 발생했을 경우 catch구문에서 특정 작업을 수행해야하므로 이때 오버헤드가 발생한다.