The framework manages HTTP Authentication header in a special manner. The goal is to ease implmenetation burden on client applications while providing flexibility for custimization. It offers the application an API to the header on two levels: per ByRest interface, and application global. Both are optional. 

# Per Interface
The following are the use cases supported by the framework on a per-interface basis.

## Basic Auth
To call a REST endpoint that requires HTTP Basic Auth. Annotate the interface as below:

```
@ByRest(value = "${api.url}", auth = @Auth(value = "${api.username}:${api.password}", type = Type.BASIC))
public interface AuthProxy {
    ...
}
```
Note the `@Auth` element: With the type set to BASIC, the value should be a plain-text string in the format of `"${username}:{$password}"`. The framework will encode the string according to HTTP specification before setting it as the value.

While the `@Auth` value does take hard-coded string, it's probably a good idea to use property variables and have the username and password configured by Spring.

## Bearer

For an endpoint that requires Bearer token authentication, annotate the interface as below:
```
@ByRest(value = "${api.url}", auth = @Auth(value = "${api.token}", type = Type.BEARER))
public interface AuthProxy {
    ...
}
```

For `@Auth.type` BEAER, `@Auth.value` should be the toke value.

## ASIS

## Bean

The default behavior, if not declared as above, for a ByRest interface is to follow the AuthenticationProvider bean. See next section on AuththenticationProvider bean for details on how Authentication header is handled for these interfaces on the application-global scope.



# AuthenticationProvider
The application can optionally define a Spring bean of type `me.ehp246.aufrest.api.rest.AuthenticationPRovider` that applies globally to all ByRest interfaces that have the AuthType set to DEFAULT. For each request made by these interfaces, the framework calls the bean for the value of Authentication header passing in the target URI as the parameter. The returned value is set to the header **as is** for the request with no further processing.

The bean is called once for each requst, i.e., each invocation of a method on an interface.

If the bean does not exist, or if the returned String value is null/empty/blank, the request will not have Authentication header.

The global bean only applies to the interfaces that have AuthType at DEFAULT. It does not apply to the interfaces that have per-interface authentication applied.

The following is an example that implements Basic Auth for an endpoint only for the first call:
```
@Bean
public AuthenticationProvider authProvider() {
    final var countRef = new AtomicReference<Integer>(0);
    return uri -> {
        if (uri.getPath().contains("basic-auth") && countRef.get() == 0) {
            countRef.getAndUpdate(i -> i + 1);
            return HttpUtils.basic("postman", "password");
        }
        return null;
    };
}
```