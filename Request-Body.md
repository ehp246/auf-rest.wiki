The library determines the request body parameter and its transformation to HTTP request body by inspecting the method signature and the `@ByRest.contentType` annotation. The following defines the process in the descending priority order.

# `application/x-www-form-urlencoded`
If the content type is set to this value, the query parameters, parameters annotated by `@OfQuery`, will be sent as the HTTP body. Any specified body parameter as documented from below is ignored. 

E.g.,
```java
@ByRest(value = "${api.base}", contentType = "application/x-www-form-urlencoded")
public interface Api {
    void post(@OfQuery("name") String name);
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
If there is no parameter of the above types, the library looks for the first parameter annotated by `@OfBody`. If one is found, it is accepted as the body parameter. The rest are ignored.

If no explicitly-annotated parameter is found, the library looks for the first parameter that is not annotated by any of the following:
1. `OfHeader`
1. `@OfPath`
1. `@OfQuery`
1. `@OfAuth`
1. `@AuthBean.Param`

The first one, if one exists, is accepted as the body parameter. If none is found, the request will have no body. 

For the found body parameter, the library follows this process:
1. If the argument of the parameter is `null`, the request will have no body.
1. If the content type is set to `text/plain`, the argument will be transformed to `String` by `java.lang.Object.toString()`.
1. If the content type is set to `application/json`, the argument will be transformed to JSON text.
1. Otherwise, the library raises an `IllegalArgumentException` on the invocation.

# Serialization to JSON
## Parameter Type
When serializing a body parameter, Auf REST respects the declared type from the method signature. An argument that is of a polymorphic type might result in different JSON payload depending on the declared parameter type on the method. For details, see <a href='https://javadoc.io/static/com.fasterxml.jackson.core/jackson-databind/2.14.1/com/fasterxml/jackson/databind/ObjectMapper.html#writerFor-java.lang.Class-'>here</a>.

## `@JsonView`
Auf REST supports `@JsonView` on the request body. E.g.,:
```java
@ByRest("${api.base}")
interface Api {
    void post(@JsonView(RestView.class) Account account);
}
```

Auf REST provides a built-in class `me.ehp246.aufrest.api.spi.RestView` which applications can take advantage of to reduce boiler-plate code. For details on `@JsonView`, see <a href='https://javadoc.io/doc/com.fasterxml.jackson.core/jackson-annotations/2.13.3/com/fasterxml/jackson/annotation/JsonView.html'>here</a>.