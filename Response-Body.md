By default, Auf REST de-serializes response body using the [`aufRestObjectMapper`](https://github.com/ehp246/auf-rest/wiki/ObjectMapper) bean to a business object of the return type as declared by the method. 

The following are a few ways to overwrite this behavior for advanced use cases. They are documented in the order of priority from high to low.

# Body Handler Parameter

The method can pass in a `java.net.http.HttpResponse.BodyHandler<T>` to process the response body per invocation, bypassing the built-in functionality. 

E.g.,
```java
@ByRest("${api.url}")
public interface Api {
    <T> T get(BodyHandler<T> handler);
}
```

For details on the Java API, see [here](https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpResponse.BodyHandler.html).

# Body Handler Bean
To separate the response processing logic to a dedicated bean and promote reuse, an application can take advantage of `@OfResponse.handler`.

First, define a bean as such:
```java
@Bean("asString")
BodyHandler<String> asStringHandler() {
    return BodyHandlers.ofString();
}
```

Then, reference its name in the annotation:
```java
@ByRest("${api.url}")
public interface Api {
    @OfResponse(handler = "asString")
    String get();
}
```

# `java.net.http.HttpResponse<T>`
The application can access the `HttpResponse` object by declaring it as the return type. 

E.g.,
```java
@ByRest("${api.url}")
public interface Api {
    @OfResponse(handler = "asString")
    HttpResponse<String> get();
}
```

# Generics
To return generic types without custom body handlers, use `@OfResponse.body` to specify the type parameters that are not available at runtime:

```java
@ByRest("${api.url}")
public interface Api {
    @OfResponse(body = @BodyOf({ ArrayList.class, Integer.class }))
    List<Integer> get();

    @OfResponse(body = @BodyOf({ ArrayList.class, Integer.class }))
    HttpResponse<List<Integer>> getAsResponse();
}
```
Only `Set` and `List` are supported. No `Map`.

# `Void` and `void`
In this case, the invocation will return without a return value and the response body will be discarded if the request is successful. See [here](https://github.com/ehp246/auf-rest/wiki/Exception-and-Error-Response) for details on the definition of successful status codes.

# `@JsonView`