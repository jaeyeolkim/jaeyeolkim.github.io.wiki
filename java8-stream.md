## java8 Stream
* Stream은 java8부터 추가된 컬렉션(배열 포함)의 저장 요소를 하나씩 참조해서 람다식으로 처리할 수 있도록 해주는 반복자이다.
* 반복자 스트림 예제
```java
import java.util.Arrays;
import java.util.Iterator;
import java.util.List;
import java.util.stream.Stream;

public class IteratorVsStreamExample {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("kim", "lee", "park");

        //Iterator 이용
        Iterator<String> iter = list.iterator();
        while(iter.hasNext()){
            System.out.println(iter.next());
        }

        System.out.println();

        //Stream 이용
        Stream<String> stream = list.stream();
        stream.forEach(name -> System.out.println(name));
    }
}
```
* 결과
```
kim
lee
park

kim
lee
park
```
* _참조 : 이것이 자바다, p782_