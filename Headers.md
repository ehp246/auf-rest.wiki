The framework allows an application to define HTTP headers at three levels for out-going requests. From the lowest priority to the highest, they are `HeaderProvider` bean that provides headers for the whole application, `HeaderContext` class that exposes an interface to specify headers on per-thread scope, and `@RequestHeader` annotation that is applied to parameters to define headers per-request.

All three sources are optional.

If there are name collisions from different header sources, the values from higher-priority source overwrites the ones from the lower without warning. In another word, per-request `@RequestHeader` overwrites per-thread `HeaderContext`. `HeaderContext` overwrites global `HeaderProvider`.

Framework headers, e.g., 'Content-Type', 'Authorization', and etc., are generated internally. Any values provided by these sources are ignored and have no effect on the HTTP request.

# `me.ehp246.aufrest.api.rest.HeaderProvider`

The following example shows how to set a custom application name header whose value does not change between requests and a request id that is unique for each request. The two headers will be set on all out-going requests from the application.
```java
@Bean
public HeaderProvider headerProvider() {
    final var map = new HashMap<String, List<String>>();
    map.put("x-application-name", List.of("aufrest-demo"));

    return req -> {
        map.put("x-aufrest-demo-request-id", List.of(UUID.randomUUID().toString()));
        return map;
    };
}
```

# `me.ehp246.aufrest.api.rest.HeaderContext`

`HeaderContext` exposes an interface for application to provide headers across the call stack implicitly to the framework so they can be added to out-going requests. The following is an example of how to propagate a client-provided tracing id to the downstream service:

```java
```

# `org.springframework.web.bind.annotation.RequestHeader`
Use this annotation to provide a header via a `ByRest` method parameter. 
```java
@ByRest("${postman.echo.base}/get")
public interface Echo {
	EchoResponseBody getWithHeader(@RequestHeader("x-aufrest-demo-request-id") String reqId);
    EchoResponseBody get(@RequestHeader Map<String, List<String>> headers);
}
```