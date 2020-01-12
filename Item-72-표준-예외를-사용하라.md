## Item 72 표준 예외를 사용하라

### 재사용되는 기본적인 unchecked exceptions 목록
| Exception	 | Occation for Use|
|---|:---:|
| `IllegalArgumentException` | 허용하지 않는 값이 인수로 건네졌을 때 | 
| `IllegalStateException` | 객체가 메서드를 수행하기에 적절하지 않은 상태일 때  | 
| `NullPointerException	` | null을 허용하지 않는 메서드에 null을 건넸을 때 | 
| `IndexOutOfBoundsException	` | 인덱스가 범위를 넘어섰을 때 | 
| `ConcurrentModificationException	` | 허용하지 않는 동시 수정이 발견됐을 때 | 
| `UnsupportedOperationException	` | 호출한 메서드를 지원하지 않을 때 | 

### 그 외에 적합한 상황에서 재사용 
| Exception	 | Occation for Use|
|---|:---:|
| `ArithmeticException` | 정수를 0으로 나눌때  | 
| `NumberFormatException` | 잘못된 숫자포멧을 Number로 캐스팅할때  | 

### 최대한 상황에 부합한다면 항상 표준 예외를 재사용하라
> API문서를 참고하여 예외의 이름 뿐만 아니라 예외가 던져지는 맥락에도 부합할 경우에만 재사용하자. 

### Exception, RuntimeException, Throwable, Error는 직접 재사용하지말자.
> 여러 성격의 예외들을 포괄하는 클래스이므로, 추상 클래스라고 생각하고 사용해야한다. 

### 예외를 발생시키는 조건이 해당 예외의 문서에 기술한 것과 일치해야한다. 
> 이름만 보고 재사용하면 안되고, 의미적으로 재사용이 가능해야 한다.
