By default, Auf REST de-serializes response body using the [`aufRestObjectMapper`](https://github.com/ehp246/auf-rest/wiki/ObjectMapper) bean to a business object of the return type as declared by the method. 

The following are a few ways to customize the process. They are documented in the order of priority from high to low. 

# Custom handlers
## Body Handler Parameter

The method can pass in a `java.net.http.HttpResponse.BodyHandler<T>` to process the response body per invocation, bypassing the built-in functionality. 

E.g.,
```java
@ByRest("${api.base}")
public interface Api {
    <T> T get(BodyHandler<T> handler);
}
```

For details on the Java API, see [here](https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpResponse.BodyHandler.html).

## Body Handler Bean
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
@ByRest("${api.base}")
public interface Api {
    @OfResponse(handler = "asString")
    String get();
}
```

# Return types
## `java.net.http.HttpResponse<T>`
The application can access the `HttpResponse` object by declaring it as the return type. 

E.g.,
```java
@ByRest("${api.base}")
public interface Api {
    @OfResponse(handler = "asString")
    HttpResponse<String> get();
}
```

## `java.net.http.HttpHeaders`
Applications can access the response headers by declaring it as the return type. 

For all headers:
```java
@ByRest("${api.base}")
public interface Api {
    HttpHeaders get();

    @OfResponse(value = Bind.HEADER)
    Map<String, List<String>> getMap();
}
```

Named headers:
```java
@ByRest("${api.base}")
public interface Api {
    @OfResponse(value = Bind.HEADER, header = "x-aufrest-header")
    String get();

    @OfResponse(value = Bind.HEADER, header = "x-aufrest-header")
    List<String> getList();
}
```
In above cases, response body will be discarded.

## Generics
To return generic types without custom body handlers, use `@OfResponse.body` to specify the type parameters that are not available at runtime:

```java
@ByRest("${api.base}")
public interface Api {
    @OfResponse(body = @BodyOf({ ArrayList.class, Account.class }))
    List<Account> get();

    @OfResponse(body = @BodyOf({ ArrayList.class, Account.class }))
    HttpResponse<List<Account>> getAsResponse();
}
```
Only `Set` and `List` are supported. No `Map`.

## `Void` and `void`
In this case, the invocation will return without a return value and the response body will be discarded if the request is successful. See [here](https://github.com/ehp246/auf-rest/wiki/Exception-and-Error-Response) for details on the definition of successful status codes.

## `@JsonView`
Auf REST supports Jackson's `@JsonView` on response body. E.g.,

```java
@ByRest("${api.base}")
public interface Api {
    @OfResponse(body = @BodyOf({ ArrayList.class, Account.class }))
    @JsonView(RestView.class)
    List<Account> get();
}
```

Auf REST provides a built-in class `me.ehp246.aufrest.api.spi.RestView` which applications can take advantage of to reduce boiler-plate code. For details on `@JsonView`, see <a href='https://javadoc.io/doc/com.fasterxml.jackson.core/jackson-annotations/2.13.3/com/fasterxml/jackson/annotation/JsonView.html'>here</a>.