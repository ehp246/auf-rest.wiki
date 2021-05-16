Welcome to Auf REST wiki!

`@ByRest`-annotated interfaces are implemented by the library automatically and made available for injection/autowiring as Spring beans. Method invocations on the interfaces are transformed into HTTP requests and the responses received are returned as method returns. At the application level, these interfaces can be considered proxies of remote REST endpoints. The library hides low-level details of HTTP request/response implementation so that the application can focus on high-level dependencies between services.

Without having to implement the interfaces, the application does not need to be concerned with test coverage for non-business logic.

If you are curious on the low-level implementation technique used by the library, look into `java.lang.reflect.Proxy` class.

Java's built-in `java.net.http.HttpClient` introduced in JDK 11 is used for HTTP communication. See the details [here](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html).