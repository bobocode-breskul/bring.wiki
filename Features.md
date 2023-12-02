- **Dependency Injection Container**:
    - Ensures a fast failure: The application won't run if configured improperly. This includes scenarios like missing dependency bean definitions, cyclic bean dependencies, invalid bean naming, multiple bean constructors, and multiple `@Autowired` constructors.

- **Bean declaration**:
    - Declare beans in two ways:
        - By annotation
        - By java configuration (partially, singletone only)

- **Bean Dependencies Processing**:
    - Inject dependencies by type, supporting:
        - Direct class
        - Interface usage
        - Injection by name
        - Injection by qualifier
        - Injection by primary
        - Injection by `@Autowired` constructor parameter

- **Injection strategy**: By constructor only

- **Bean Scope Options**:
    - Singletone
    - Prototype

- **Embedded Tomcat HTTP Server**:
    - Efficiently deploy and run your application with the built-in Tomcat-based HTTP server.

- **Dispatcher mapping**:
    - RestControllers as IoC beans
    - RequestMapping for class
    - CRUD mapping for methods (GET, POST, PUT, DELETE, HEAD)

- **Controller Method Parameters Injection (Combination)**:
    - Inject parameters using a combination of:
        - `HttpServletRequest`/`HttpServletResponse`
        - `@RequestBody` annotation for plain text or JSON
        - `@RequestParam` annotation
        - User-friendly request wrapper, `BringRequest` object as plain text or JSON

-  **Controller Response Handling**:
    - Handle responses with ease:
        - Support any raw object in plain text or JSON
        - Use the user-friendly `BringResponse` for bytes, plain text, or JSON

- **Custom Exception Handling**:
    - Customize how exceptions are handled with flexible advice.
- **Application Properties**:
    - Easily control your application's configuration using properties:
        - Configure the embedded Tomcat port
        - Adjust logging levels
        - Toggle the banner on or off