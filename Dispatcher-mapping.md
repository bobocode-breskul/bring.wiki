# Web

-   **Dispatcher mapping**:
    -   RestControllers as IoC beans
    -   RequestMapping for class
    -   CRUD mapping for methods (GET, POST, PUT, DELETE, HEAD)

Let's create our simple CRUD controller.

Create new controller PictureController and add two annotations `@RestController` and `@RequestMapping("/pictures")`, where `/pictures`  web path.

```java 
@RestController  
@RequestMapping("/pictures")  
public class PictureController {}
```

Then let's add new methods that will handle `GET`, `POST`, `PUT`, `DELETE` requests.
```java 
@RestController  
@RequestMapping("/pictures")  
public class PictureController {


}
```



To add new RestController 
