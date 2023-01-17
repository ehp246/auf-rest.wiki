# Local Exceptions
By default, the library throws only `RuntimeException`. If a checked exception is raised during execution, e.g., `IOException`, the library wraps it in a `RuntimeException`. 

An application can declare a method with `throws` clause to catch checked exceptions explicitly. In which case, the exception will be thrown as-is without being wrapped. As of now, the only checked exceptions that can originate locally on the client side are: `IOException` and `InterruptedException`.

For example:
```java
@ByRest("${api.base}")
public interface Api {
    void get();

    void delete() throws IOException, InterruptedException;
}

```

If an `IOException` is raised from a `get()` invocation, a `RuntimeException` with the cause set to the `IOException` will be thrown.

If an `IOException` happens on `delete()`, it will be thrown directly.

# Error Response Exceptions
In the case where a HTTP request is made and a response is received but the response status code is equal or greater than 300, the library will abort the invocation by throwing a `me.ehp246.aufrest.api.exception.UnhandledResponseException` which provides access to request and response objects. See its JavaDoc for details. 

To explicitly catch an error response as a checked exception, a method can declare `throws` clause with the following exceptions:
* `RedirectionResponseException`

  when the response status code is between 300 and 399.

* `ClientErrorResponseException`

  when the response status code is between 400 and 499.

* `ServerErrorResponseException`

  when the response status code is between 500 and 599.

If the response status code is greater than 599, `ErrorResponseException`.

For example:
```java
@ByRest("${api.base}")
public interface Api {
    void get();

    void delete() throws RedirectionResponseException;

    void post() throws ClientErrorResponseException, ServerErrorResponseException;
}
```
If encountered, the library will throw the above checked exceptions declared in the `throws` clause directly. 

There are sub-types for both `ClientErrorResponseException` and `ServerErrorResponseException` that are targeted for often-seen error status codes. E.g., `BadRequestException`, `ServiceUnavailableException` Check JavaDoc for details.