`@ByRest`-annotated interfaces are the central API supported by the library. These custom interfaces are implemented by the library automatically and made available for injection as Spring beans. Method invocations on the interfaces are transformed into HTTP requests, and the responses received are returned either as business objects or thrown as exceptions depending on status code. 

E.g., the following interface implements a simple HTTP `GET ${api.base}` that takes no query parameters and returns the response body as a custome `Schedule` object:
```java
@ByRest("${api.base}")
public interface Api { 
    Schedule get();
}
```

# Target Type
`@ByRest` can be placed on `interface` and only on `interface`. The target does not have to be a top-level type, and can be nested inside another type. It does not have to be `public`.

The interface name, e.g., `ScheduleApi`, is not important when it comes to REST commnunication. 

`@ByRest.value` defines target root URL for all requests originated from the interface. `@OfMapping.value` can be applied to individual method to append to the root to modify the URL for a specific method. The modification is simple concatenation.

# HTTP Method
The HTTP method for requests is derived from the method name.

If a method declared by a `@ByRest` interface is not annotated by `@OfMapping`, its name must be prefixed with one of the supported HTTP method names. The letter casing is not important. Auf REST uses the prefix in upper-case as HTTP method for outgoing requests. The following are supported HTTP methods and example method names:

| HTTP Method | Interface Method |
|-----------|------------|
| GET | get |
| POST | postSchedule |
| PUT | putById |
| DELETE | deleteById |
| PATCH | patchSchedule |

To specify HTTP method explicitly, use `@OfMapping` . E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
	@OfMapping(method = "POST")
	void create(Schedule schedule);
}
```
The letter casing is not important. The string is always changed to upper-case for requests.

# Query Parameters
To define query parameters, apply the following annotation on method parameters: 
`org.springframework.web.bind.annotation.RequestParam`

E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
    Schedule get(@RequestParam("firstName") String firstName, @RequestParam("lastName") String lastName);
}
```

# Path Parameters
To define path parameters, apply the following annotation on method parameters: 
`org.springframework.web.bind.annotation.PathVariable`

```java
@ByRest("${api.base}")
public interface ScheduleApi {
    @OfMapping("/{scheduleId}")
    Schedule get(@PathVariable("scheduleId") String scheduleId);
}
```
Annotated `Map<String, String>` parameter is supported as well. Check Spring's document for the above annotations for the details.

# Request Body
To define a parameter for request body, apply the following annotation:
`org.springframework.web.bind.annotation.RequestBody`

If no `@RequestBody` is present, the first parameter that is not annotated is treated as request body.
E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    void put(@RequestParam("firstName") String firstName, @RequestParam("lastName") String lastName, Schedule schedule);
}
```
Auf REST will use the argument of the `schedule` parameter to generate request body. 

Auf REST takes only the first un-annotated parameter as the body. If there are more than one un-annotated parameters, only the first is used, and the rest are ignored.

If the method does not declare such an un-annotated parameter, the request will not have a body.

See [here](Request-Body.md) for more.

# Response and Return Type

In most cases, once a successful response is received, i.e., HTTP status code is 2xx, Auf REST will de-serialize the response body to a Java object of the return type declared by the method. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi {
    @OfMapping("/{scheduleId}")
    Schedule get(@PathVariable("scheduleId") String scheduleId);
}
```
In case of a 2xx status code, the response body is de-serialized to a `Schedule` object.

If the response status code is equal to or larger than 300, the invocation aborts by throwing an exception. See [here](https://github.com/ehp246/auf-rest/wiki/Exception-Dispatching) for more.

In addition to application types, the library also supports a few special return types as documented below.

## `Void and void`

A method can declare to return `Void` or `void`. E.g.,
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    void post(Schedule schedule);
}
```

Upon invocation of such a method, the library sends out a request, waits for a response, then returns the invocation discarding the response. In another word, the library goes through the same request/response process as usual. The only difference is the response is discarded. The invocation returns normally when the response is a success, i.e., status code is 2xxx. For other cases, the usual [exception dispatching](https://github.com/ehp246/auf-rest/wiki/Exception-Dispatching) applies.

This method signature can be used for cases where a success confirmation is desired but not the response detail.

## `java.net.http.HttpResponse`
A method can declare a return type of `java.net.http.HttpResponse`:
```java
@ByRest("${api.base}")
public interface ScheduleApi { 
    HttpResponse<String> post(Schedule schedule);
}
```

For this method signature, the library sends the request as usual, and returns the response, if one is received, as is. I.e., as long as a response is received, regardless the status code, the invocation returns to the application with the response. The response body, if any, by default, is read by the library as plain `String`. Non-parameterized `HttpResonse` is treated as `HttpResonse<String>`. 

The signature provides HTTP-level access to the application for custom response processing. 

See [here](Response-Body.md) for more on responses and return types.
