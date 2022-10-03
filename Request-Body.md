The library determines the request body parameter and its transformation to HTTP request body by inspecting the method signature and the `@ByRest.contentType` annotation. The following defines the process in the decensending priority order.

# `application/x-www-form-urlencoded`
If the content type is set to this value, the query parameters, parameters annotated by `@RequestParam`, will be sent as the HTTP body. Any specified body paramter as documented from below is ignored. 

E.g.,
```java
@ByRest(value = "${api.base}", contentType = "application/x-www-form-urlencoded")
public interface Api {
    void post(@RequestParam("name") String name);
}
```
Note the value applies even when there is no query parameter declared on the method.

# Recognized Types
The library looks for and recognizes the following types, in the descending priority order as listed, first on the method signature as the body parameter. The content type is defined by `@ByRest`. If un-specified, the content type is set to `application/json`.
1. `java.net.http.HttpRequest.BodyPublisher`
1. `java.io.InputStream`
1. `java.nio.file.Path`

For `Path` body, the content type will be set to `multipart/form-data` regardless of the content type specified.

# The Rest
If there is no parameter of the above types, the library looks for the first parameter annotated by `org.springframework.web.bind.annotation.RequestBody`. If one is found, it is accepted as the body parameter. The rest are ignored.

If no explicit `@RequetBody`-annotated parameter is found, the library looks for the first parameter that is not annotated by any supported annotations. The first one, if one exists, is accepted as the body parameter. If none is found, the request will have no body. 

For the found body parameter, the library follows this process:
1. If the argument of the parameter is `null`, the request will have no body.
1. If the content type is set to `text/plain`, the argument will be transformed to `String` by `java.lang.Object.toString()`.
1. If the content type is set to `application/json`, the argument will be transformed to JSON text.
1. Otherwise, the library raises an `IllegalArgumentException` on the invocation.

