Auf REST allows an application to provide HTTP headers at multiple binding points for out-going requests. From the lowest priority to the highest, they are global `HeaderProvider` bean that provides headers for the whole application, `HeaderContext` class that exposes an interface to specify headers on per-thread scope, and `@RequestHeader` annotation that is applied to parameters to bind headers at argument passing.

All bindings are optional.

If there are name collisions from different header binding points, the values from higher priority overwrites the ones from the lower without warning. In another word, `@RequestHeader` overwrites per-thread `HeaderContext`. `HeaderContext` overwrites global `HeaderProvider`.

# Global `HeaderProvider` Bean

`me.ehp246.aufrest.api.rest.HeaderProvider` is an interface an application can implement as a Spring bean to provide headers for all out-going requests. For each request, the framework passes in the `me.ehp246.aufrest.api.rest.RestRequest` object and expects a `Map<String, List<String>>` of header names and values which it will populate HTTP request with. The following example shows how to set a custom application name header whose value does not change between requests and a request id that is unique for each request. The two headers will be set on all out-going requests from the application.

```java
@Bean
public HeaderProvider headerProvider() {
    final var map = new HashMap<String, List<String>>();
    map.put("x-application-name", List.of("aufrest-demo"));
    
    final var idList = new ArrayList<String>();
    map.put("x-aufrest-demo-request-id", idList);

    return req -> {
        idList.clear();
        idList.add(UUID.randomUUID().toString());
        return map;
    };
}
```

# Per Thread

`me.ehp246.aufrest.api.rest.HeaderContext` provides an API for an application to provide headers across the call stack implicitly to the framework so they can be added to out-going requests. It works in a similar fashion as `org.slf4j.MDC` or `org.apache.logging.log4j.ThreadContext` by the help of `java.lang.ThreadLocal`. The following is an example of how to relay a client-provided trace id to a downstream service. Implementing in a `org.springframework.web.servlet.HandlerInterceptor`, an application needs only to retrieve the id from an in-coming client request then set it to the context. The framework will take care of adding the header to all out-going requests triggered by the client request. 

```java
public class HeaderContextInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(final HttpServletRequest request, final HttpServletResponse response, final Object handler)
            throws Exception {
        Optional.ofNullable(request.getHeader("traceparent")).ifPresent(value -> HeaderContext.set("traceparent", value));
        return true;
    }
}
```

Implemented on top of `ThreadLocal`, this propagation over call-stack comes with the usual short-coming. I.e., if an application generates a request asynchronously on a different thread, the application needs to implement propagation and clean-up of context headers explicitly. The following is an example of such implementation.

```java
// Make a copy on the current thread.
final var context = HeaderContext.map();
CompletableFuture.supplyAsync(() -> {
    // Populate the new thread with the copy.
    HeaderContext.set(context);
    try {
        // Invoke a `ByRest` method and return.
    } finally {
        // Clean the headers off the new thread. This is important.
        HeaderContext.clear();
    }
});
```

# Argument Passing
To pass a header as an argument on a per-invocation basis, an application can annotate a parameter with Spring's `org.springframework.web.bind.annotation.RequestHeader`. Auf REST will set the header to the parameter value on invocation. The following example shows a few types this annotation can applied to. 

```java
@ByRest("${postman.echo.base}/get")
public interface Echo {
    // Single named header.
    EchoResponseBody getWithHeaderName(@RequestHeader("x-aufrest-demo-request-id") String reqId);
    // Headers with multiple values.
    EchoResponseBody getWithHeader(@RequestHeader Map<String, List<String>> headers);
    // Headers with single value.
    EchoResponseBody getWithHeader(@RequestHeader Map<String, String> headers);
}
```

The annotation can be applied to multiple parameters on a single method. All the headers will be collected for the request in the order in which they are defined on the method signature.

# Reserved Headers
There are headers that are managed by Auf REST explicitly. These headers can't be set via the above API. Values provided by these sources are ignored and have no effect on the out-going HTTP request.

```
authorization
content-type
accept
x-aufrest-request-id
```