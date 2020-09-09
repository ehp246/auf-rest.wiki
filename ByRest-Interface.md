`@ByRest`-annotated interfaces are implemented by the framework automatically and made available for injection/autowiring as Spring beans. Method invocations on the interfaces are transformed into HTTP requests, and the responses received are returned either as normal return or thrown as an exception. 

E.g., a simple HTTP GET:
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
	List<Schedule> get();
}
```

#Type

`@ByRest` can be placed only on interfaces. The interface name, e.g., `ScheduleApi`, is not important.

`@ByRest.value` defines target root URL for the requests. `@OfMapping.value` can be applied to individual method to append to the root to modify the URL for a specific method.

#Method name

If the method is not annotated by `@OfMapping`, its name must start with one of supported HTTP methods. The letter casing is not important. The framework uses the prefix in upper-case as HTTP method for the request. The following are supported HTTP methods and example method names:

|Method name|HTTP Method|
|-----------|----------------|
|get   | GET            |
|postSchedule| POST |
|putById| PUT|
|deleteById | DELETE|
|patchSchedule| PATCH|

Use `@OfMapping` to specify HTTP method explicitly. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
	@OfMapping(method = "POST")
	void create(Schedule schedule);
}
```
The casing is not important. The framework changes the string value to upper-case before applying it.

#Method parameters
##Annotated
The framework supports the following annotations on method parameters:

###`org.springframework.web.bind.annotation.RequestParam`

Use this annotation to define a query parameter name and value for the outgoing request. E.g.,

```java
@ByRest("${api.base}")
public interface ScheduleApi {
    Schedule get(@RequestParam("firstName") String firstName, @RequestParam("lastName") String lastName);
}
```

###`org.springframework.web.bind.annotation.PathVariable`

Use this annotation to define a path variable name and value. 
```java
@ByRest("${api.base}")
public interface ScheduleApi {
    @OfMapping("/{scheduleId}")
    Schedule get(@PathVariable("scheduleId") String scheduleId);
}
```

Note as of this writing, the framework supports only simple name/value pairs for `RequestParam` and `PathVariable`. Annotated `Map<String, String>` parameter type is not supported yet.

##Un-annotated
Method parameter that is not annotated as above is used as request body provider.
E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    void put(@RequestParam("firstName") String firstName, @RequestParam("lastName") String lastName,
			Schedule schedule);
}
```
The framework uses the `schedule` object to generate request body. 

The framework only takes the first un-annotated parameter as the body provider. If there are more than one un-annotated parameters, only the first is used, and the rest are ignored.

If the method does not declare such an un-annotated parameter, the request will not have a body.

# Return type

In most causes, once a successful response is received, i.e., HTTP status code is 2xx, the framework uses the response body to generate a Java object of the declared return type of the method. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
    @OfMapping("/{scheduleId}")
    Schedule get(@PathVariable("scheduleId") String scheduleId);
}
```
In case of a 2xx status code, the framework deserializes the response body to a `Schedule` object.

Beside normal response processing, the framework also supports a few special return types as documented below.

## `Void and void`

A method can declare to return `Void` or `void`. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    void post(Schedule schedule);
}
```

Upon invocation of such a method, the framework sends out a request, waits for a successful response, i.e., status code is 2xxx, then returns the method call discarding the response. In another word, the framework goes through the same request/response process as usual. The only difference is the response is discarded. The invocation returns normally only when a success is received. The usual exception management applies the same. This method signature can be used for the cases where a success confirmation is required, and the response detail is not important.

## `java.net.http.HttpResponse`

A method can have a return type of `java.net.http.HttpResponse`:
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    HttpResponse<String> post(Schedule schedule);
}
```

For this method signature, the framework sends the request, and returns the response with minimum processing. I.e., as long as a response is received, regardless the status code, the invocation returns it normally without raising any exception. The response body, if any, by default, is read by the framework as plain `String`. Non-parameterized `HttpResonse` is treated as `HttpResonse<String>`. The signature provides low-level access to the application for custom response processing. 
 
## `java.util.concurrent.CompletableFuture`

If the method declares a return type that is assignable from `java.util.concurrent.CompletableFuture`, e.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    CompletableFuture<HttpResponse<String>> post(Schedule schedule);
}
```
the framework, instead of executing request/response synchronously and blocking the invocation, submits the request/response process to the default `ForkJoinPool.commonPool()` to be executed asynchronously, and returns a `CompletableFuture` immediately. The execution pool is not configurable for now. The resolved value type of the `CompletableFuture` defaults to `HttpResonse<String>`. If there is any exception during the execution, it follows the `CompletableFuture` object, not the method invocation.
 
# Exception management

The framework throws only `RuntimeException`. If a checked exception is raised during a method invocation, the framework wraps it in a `RuntimeException` including a timeout situations.

If a response is received and its status code is equal or larger than 300, the framework raises a `me.ehp246.aufrest.api.exception.UnhandledResponseException` which provides access to request and response objects. See its Javadoc for details. This process does not apply to the method that asks for a `HttpResponse` return. See [here](#return-type) for details. 