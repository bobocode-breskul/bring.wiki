# Bring

![image](https://github.com/bobocode-breskul/bring/assets/60611618/c60afd0c-8083-485a-93a9-184609c7b3a0)


Welcome to the bring wiki!

Bring is a custom web framework that combines HTTP request handling with a Dependency Injection container.

* [Getting Started](https://github.com/bobocode-breskul/bring/wiki/Getting-Started)
* [Architecture](https://github.com/bobocode-breskul/bring/wiki/Architecture)
* [Deployment](https://github.com/bobocode-breskul/bring/wiki/Deployment)
* [Application Properties](https://github.com/bobocode-breskul/bring/wiki/Application-properties)

## Features

### HTTP Server

- Bring provides an API for handling HTTP requests and creates a servlet-based HTTP server.
- It simplifies the creation of endpoints, access to headers, request body processing, response construction, and error resolution.
- The framework efficiently serves multiple users concurrently.

### Dependency Injection Container

- Bring includes an API for configuration to instruct the container on object creation and field injection.
- Configuration can be stored in various formats such as XML, JSON, property text files, Java, annotations, and more.
- All objects created by the container are stored in a context or register of objects.

### Error Handling

Bring gracefully handles errors with appropriate exceptions and clear error messages. Users receive instructions on how to resolve issues. Detailed logging helps diagnose problems.