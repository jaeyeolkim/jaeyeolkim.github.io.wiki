## java8 functional interface
* java8부터는 빈번하게 사용되는 함수적 인터페이스(functional interface)는 java.util.function 표준 API 패키지로 제공한다.
* 이 패키지에서 제공하는 함수적 인터페이스의 목적은 메소드 또는 생성자의 매개 타입으로 사용되어 람다식을 대입할 수 있도록 하기 위해서이다.
* java8부터 추가되거나 변경된 API에서 이 함수적 인터페이스들을 매개 타입으로 많이 사용한다.
* java.util.function 패키지의 함수적 인터페이스는 추상 메소드의 매개값과 리턴값의 유무로 다음과 같이 구분할 수 있다.
  * Consumer
    * 매개값 O, 리턴값 X
  * Supplier
    * 매개값 X, 리턴값 O
  * Function
    * 매개값 O, 리턴값 O
    * 주로 매개값을 리턴값으로 매핑(타입 변환)
  * Operator
    * 매개값 O, 리턴값 O
    * 주로 매개값을 연산하고 결과값을 리턴
  * Predicate
    * 매개값 O, 리턴 타입은 boolean
    * 매개값을 조사해서 true/false를 리턴

* *출처 : 이것이 자바다, p689*