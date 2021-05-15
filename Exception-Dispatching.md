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

To explicitly catch an error response as a checked exception, application can declare `throws` clause with the following supported exceptions.
* ``RedirectionResponseException``

if the response status code is between 300 and 399.

* ``ClientErrorResponseException``

if the response status code is between 400 and 499.

* ``ServerErrorResponseException``

if the response status code is between 500 and 599.

If the response status code is greater than 599, ``UnhandledResponseException``, a ``RuntimeException``, will be thrown.

For example:
```java
@ByRest("${api.base}")
interface RestApi {
    void get();

    void delete() throws RedirectionResponseException;

    void post() throws ClientErrorResponseException, ServerErrorResponseException;
}
```
If encountered, the library will throw the above checked exceptions declared in the ``throws`` clause directly. All other checked exceptions will be thrown wrapped in a `RuntimeException`.

Above process does not apply to methods that declare a `HttpResponse` return. In which case, the received response object will be always returned as normal return value regardless the status code.

For example:
```java
@ByRest("${api.base}")
interface RestApi {
    HttpResponse<String> delete() throws RedirectionResponseException;
}

```

For the above method, the library will always return the response, as long as one is received, and never throw a response exception.