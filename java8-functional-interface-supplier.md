## Supplier functional interface example
* Supplier 의 특징은 매개 변수가 없고 리턴값이 있는 getXXX() 메소드를 가지고 있다.
* 이 메소드들은 실행 후 호출한 곳으로 데이터를 리턴(공급)하는 역할을 한다.

```java
import java.util.function.IntSupplier;
import java.util.function.Supplier;

public class SupplierExample {
    public static void main(String[] args) {
        Supplier<String> supplier = () -> {
            return "supplier";
        };
        System.out.println(supplier.get());

        IntSupplier intSupplier = () -> {
            return (int) (Math.random() * 6) + 1;
        };

        int num = intSupplier.getAsInt();
        System.out.println(num);
    }
}
```

* 결과
```
supplier
4
```

* _출처 : 이것이 자바다, p693_