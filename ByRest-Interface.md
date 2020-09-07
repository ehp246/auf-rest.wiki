`@ByRest`-annotated interfaces are implemented by the framework automatically and made available for injection/autowiring as Spring beans. Method invocations on the interfaces are transformed into HTTP requests, and the responses received are returned either as normal return or thrown as an exception. 

E.g., an simple HTTP GET:
```java
@ByRest("${echo.base}/get")
interface EchoGet {
	EchoResponseBody get();
}
```
**URL**

The URL is defined by the interface-level `@ByRest.value`. 

**HTTP method**

Without method-level annotation `@OfMapping`, the framework checks the prefix of the method name for HTTP method ignoring letter casing. So `get` maps to GET.
 
# Query parameters
# Request body
# Response status
# Response body