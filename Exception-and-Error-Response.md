# Local Exceptions
By default, the library throws `RestFnException` when encountering a client-side error. If a checked exception is raised during execution such that a response won't or can't be received due to a client-side issue, e.g., `IOException`, the library wraps it in a `RestFnException` which is a `RuntimeException`. 

An application can declare a method with `throws` clause to catch checked exceptions explicitly. In which case, the exception will be thrown as-is without being wrapped. As of now, the only checked exceptions that can originate locally on the client side are: `IOException` and `InterruptedException`.

For example:
```java
@ByRest("${api.base}")
public interface Api {
    void get();

    void delete() throws IOException, InterruptedException;
}

```

If an `IOException` happens from a `get()` invocation, a `RestFnException` will be thrown with the cause set to the `IOException`.

If an `IOException` happens on `delete()`, it will be thrown directly.

# Error Response
In the case where a HTTP request is made and a response is received but the response status code is equal or greater than 300, the library will abort the invocation by throwing a `me.ehp246.aufrest.api.exception.UnhandledResponseException` which provides access to the request and response objects. See its JavaDoc for details. 

To explicitly catch an error response as a checked exception, a method can declare `throws` clause with the following exceptions:
* `RedirectionException`

  when the response status code is between 300 and 399.

* `ClientErrorException`

  when the response status code is between 400 and 499.

* `ServerErrorException`

  when the response status code is between 500 and 599.

* `ErrorResponseException`

  when the response status code is 600 and larger.


For example:
```java
@ByRest("${api.base}")
public interface Api {
    void get();

    void delete() throws RedirectionException;

    void post() throws ClientErrorException, ServerErrorException;
}
```
If encountered, Auf REST will throw the above checked exceptions declared in the `throws` clause directly without wrapping. 

There are inherited exception types of `ClientErrorException` and `ServerErrorException` that target often-seen error status codes. E.g., `BadRequestException` on 400, `ServiceUnavailableException` on 503. Check JavaDoc for details.