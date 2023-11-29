Here is a quick teaser of a complete Bring application in Java:

Add BringContainer.run("org.example") to your main method, where "org.example" is your package name.

```java
package org.example;

public class Main {
  public static void main(String[] args) {
    BringContainer.run(Main.class);
  }
}
```

Then create a new Controller with following code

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