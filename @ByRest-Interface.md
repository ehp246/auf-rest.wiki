`@ByRest`-annotated interfaces are implemented by the framework automatically and made available for injection/autowiring as Spring beans. Method invocations on the interfaces are transformed into HTTP requests, and the responses received are returned either as business objects or thrown as exceptions depending on status code. 

E.g., the following interface implements a simple HTTP `GET ${api.base}` that takes no query parameters and returns the response body as a list of `Schedule` objects:
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    List<Schedule> get();
}
```

# Annotated type
`@ByRest` can be placed only on an `interface`. The target does not have to be a top-level type, and can be nested inside another type.

The interface name, e.g., `ScheduleApi`, is not important. 

`@ByRest.value` defines target root URL for all requests originated from the interface. `@OfMapping.value` can be applied to individual method to append to the root to modify the URL for a specific method. The modification is a simple concatenation.

# Method name
If a method declared by a `@ByRest` interface is not annotated by `@OfMapping`, its name must be prefixed with one of the supported HTTP methods. The letter casing is not important. The framework will use the prefix in upper-case as HTTP method for the requests. The following are supported HTTP methods and example method names:

|HTTP Method|Class Method|
|-----------|------------|
|GET   | get            |
| POST |postSchedule|
| PUT|putById|
| DELETE|deleteById|
| PATCH|patchSchedule|

To specify HTTP method explicitly, use `@OfMapping` . E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
	@OfMapping(method = "POST")
	void create(Schedule schedule);
}
```
The letter casing is not important. The string is always changed to upper-case before applied.

# Method parameters
## Annotated
The framework supports the following annotations on method parameters:

### `org.springframework.web.bind.annotation.RequestParam`

Use this annotation to define a query parameter name and value for the outgoing request. E.g.,

```java
@ByRest("${api.base}")
public interface ScheduleApi {
    Schedule get(@RequestParam("firstName") String firstName, @RequestParam("lastName") String lastName);
}
```

### `org.springframework.web.bind.annotation.PathVariable`

Use this annotation to define a path variable name and value. 
```java
@ByRest("${api.base}")
public interface ScheduleApi {
    @OfMapping("/{scheduleId}")
    Schedule get(@PathVariable("scheduleId") String scheduleId);
}
```
Annotated `Map<String, String>` parameter type is supported as well. Check Spring's document for the above annotations for the details.

## Un-annotated
The first method parameter that is not annotated as above is treated as request body provider.
E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    void put(@RequestParam("firstName") String firstName, @RequestParam("lastName") String lastName,
			Schedule schedule);
}
```
The framework will use the argument of the `schedule` parameter to generate request body. 

The framework takes only the first un-annotated parameter as the body provider. If there are more than one un-annotated parameters, only the first is used, and the rest are ignored.

If the method does not declare such an un-annotated parameter, the request will not have a body.

# Return type

In most cases, once a successful response is received, i.e., HTTP status code is 2xx, the framework will de-serialize the response body to a Java object of the return type declared by the method. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
    @OfMapping("/{scheduleId}")
    Schedule get(@PathVariable("scheduleId") String scheduleId);
}
```
In case of a 2xx status code, the framework de-serializes the response body to a `Schedule` object.

If the response status code is equal to or larger than 300, the invocation returns by throwing an exception. See [here](#exception-management) for details.

In addition to application types, the framework also supports a few special return types as documented below.

## `Void and void`

A method can declare to return `Void` or `void`. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    void post(Schedule schedule);
}
```

Upon invocation of such a method, the framework sends out a request, waits for a response, then returns the invocation discarding the response. In another word, the framework goes through the same request/response process as usual. The only difference is the response is discarded. The invocation returns normally when the response is a success, i.e., status code is 2xxx. For other cases, the usual [exception management](#exception-management) applies the . 

This method signature can be used for the cases where a success confirmation is desired but not the response detail.

## `java.net.http.HttpResponse`
A method can declare a return type of `java.net.http.HttpResponse`:
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    HttpResponse<String> post(Schedule schedule);
}
```

For this method signature, the framework sends the request as usual, and returns the response, if one is received, as is. I.e., as long as a response is received, regardless the status code, the invocation returns it to the application directly. The response body, if any, by default, is read by the framework as plain `String`. Non-parameterized `HttpResonse` is treated as `HttpResonse<String>`. 

The signature provides HTTP-level access to the application for custom response processing. 
 
# Exception management
The framework throws only `RuntimeException`. If a checked exception is raised during an invocation, e.g., response timeout, the framework wraps it in a `RuntimeException`. 

If a response is received for an invocation and its status code is equal or larger than 300, the invocation aborts by throwing a `me.ehp246.aufrest.api.exception.UnhandledResponseException` which provides access to request and response objects. See its Javadoc for details. This process does not apply to methods that declare `HttpResponse` return. See [here](#return-type) for details. 