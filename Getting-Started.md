Here is a quick teaser of a complete Bring application in Java:

```java
import com.breskul.bring.*;

@RestController
@BringApplication
public class Example {

    @RequestMapping("/")
    String home() {
        return "Hello World!";
    }

    public static void main(String[] args) {
        BringApplication.run(Example.class, args);
    }

}
```