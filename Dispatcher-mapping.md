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
  private final ObjectMapper mapper = new ObjectMapper();
  private final Map<Integer, PictureDto> storage = new HashMap<>();

  @Get
  public BringResponse<JsonNode> getAllPictures() {
    JsonNode node = mapper.valueToTree(storage);
    return BringResponse.ok(node);
  }

  @Post
  public BringResponse<JsonNode> addPicture(@RequestBody PictureDto picture) {
    storage.put(picture.getId(), picture);
    JsonNode node = mapper.valueToTree(picture);

    return new BringResponse<>(null, null, ResponseStatus.CREATED);
  }

  @Put
  public BringResponse<JsonNode> updatePicture(@RequestBody PictureDto picture) {
    storage.put(picture.getId(), picture);
    JsonNode node = mapper.valueToTree(picture);

    return BringResponse.ok(node);
  }

  @Delete
  public BringResponse<Void> removeAllPictures() {
    storage.clear();

    return new BringResponse<>(null, null, ResponseStatus.NO_CONTENT);
  }

  @Head
  public BringResponse<Void> head() {
    return new BringResponse<>(null,
        Map.of("headerkey", "HeaderValue"),
        ResponseStatus.NO_CONTENT);
  }
}
```
