Welcome to Auf REST wiki!

`@ByRest`-annotated interfaces are implemented by the library automatically and made available for injection/autowiring as Spring beans. Method invocations on the interfaces are transformed into HTTP requests and the responses received are returned as method returns. At the application level, these interfaces can be considered proxies of remote REST endpoints. The library hides low-level details of HTTP request/response implementation so that the application can focus on high-level dependencies between services.

Without having to implement the interfaces, the application does not need to be concerned with test coverage for non-business logic.

Java's built-in [`java.net.http.HttpClient`](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html) introduced in JDK 11 is used for HTTP communication. There is no other dependency in this regard.

If you are curious on the low-level implementation technique employed by `@ByRest` interfaces, look into [`java.lang.reflect.Proxy`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/reflect/Proxy.html) class.