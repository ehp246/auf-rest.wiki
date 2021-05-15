# Local Exceptions
By default, the library throws only `RuntimeException`. If a checked exception is raised during an invocation, e.g., `IOException`, the library wraps it in a `RuntimeException`. 

Application can declare a method with a `throws` clause to catch checked exceptions explicitly. In which case, the exception will be thrown as-is without being wrapped. As of now, the only checked exceptions that can originate locally are: `IOException` and `InterruptedException`.

For example:
```java
@ByRest("${api.base}")
interface RestApi {
    void get();

    void delete() throws IOException, InterruptedException;
}

```

If an `IOException` is raised from a `get()` invocation, a `RuntimeException` with the cause set to the `IOException` will be thrown.

If an `IOException` happens on `delete()`, it will be thrown directly.

# Response Exceptions
In the case where a HTTP request is successfully made and a response is received for an invocation but the response status code is equal or greater than 300, the library will, by default, abort the invocation by throwing a `me.ehp246.aufrest.api.exception.UnhandledResponseException` which provides access to request and response objects. See its Javadoc for details. 

To explicitly catch an error response as an exception, application can declare `throws` clause with the following supported exceptions.
```
RedirectionResponseException
```
```
ClientErrorResponseException
```
```
ServerErrorResponseException
```

For example:
```java
@ByRest("${api.base}")
interface RestApi {
    void get();

    void delete() throws RedirectionResponseException;

    void post() throws ClientErrorResponseException, ServerErrorResponseException;
}
```


Above process does not apply to methods that declare a `HttpResponse` return. In which case, the received response object will be returned as normal return value regardless the status code.

