By default, the library de-serliazes the reponse body using the `ObjectMapper` bean to a business object of the return type as declared on the method. 

The following are a few ways to overwrite this behavior for advanced use cases. They are documented in the order of priority from high to low.

# Body Handler Parameter

The application can pass in a `java.net.http.HttpResponse.BodyHandler<T>` to process the response body per invocation, bypassing the built-in functionality. 

E.g.,
```java
@ByRest("${api.url}")
public interface Api {
    <T> T get(BodyHandler<T> handler);
}
```

For details on the Java API, see [here](https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpResponse.BodyHandler.html).

# Body Handler Bean
To separate the response processing logic to a dedicated bean and promote reuse, the application can take advantage of `@OfMapping.responseBodyHandler` and `@ByRest.responseBodyHandler`.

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
    @OfMapping(value = "", responseBodyHandler = "asString")
    String get();
}
```
Response body handler bean are supported by both `@ByRest` and `@OfMapping`.
If both are specified, `@OfMapping` takes the precedence over `@ByRest`.

# `java.net.http.HttpResponse<T>`
The application can access the `HttpResponse` object by declaring it as the return type. 

E.g.,
```java
@ByRest("${api.url}")
public interface Api {
    @OfMapping(value = "", responseBodyHandler = "asString")
    HttpResponse<String> get();
}
```

# `@Reifying`
To return generic types without custom body handlers, use `@Reifying` to specify the type arguments that are not available at runtime:

```java
@ByRest("${api.url}")
public interface Api {
    @Reifying(Integer.class)
    List<Integer> get();

    @Reifying({ List.class, Integer.class })
    HttpResponse<List<Integer>> getAsResponse();
}
```

# `void` and `Void`
In this case, the invocation will return without a return value and the response body will be discarded if the request is succesful. See [here](Exceptions.md) for details on the definition of succesful status codes.

