Here is a quick teaser of a complete Bring application in Java:

Add BringContainer.run(Main.class) to your main method, where "Main.class" is your class annotated with annotation @BringComponentScan.

```java
package org.example;

@BringComponentScan
public class Main {
  public static void main(String[] args) {
    BringContainer.run(Main.class);
  }
}
```

Then create a new MyController class with the following code

```java
package org.example;

import io.github.bobocodebreskul.context.annotations.BringComponent;
import io.github.bobocodebreskul.context.annotations.RestController;
import io.github.bobocodebreskul.context.annotations.Get;

@RestController("/hello")
@BringComponent
public class MyController {

  @Get("/world")
  public String getHello() {
    return "Hello, world!";
  }
}
```

Now run the application and open http://localhost:8080/hello/world in your browser.