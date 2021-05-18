The framework manages HTTP Authentication header in a special manner. It offers the application an API to bind the header for a request on multiple levels. In the order of priority from low to high, the binding points are at: application global, per interface, per method, and argument passing. All these binding points are optional. A lower priority binding will be overwritten by a higher one, if one's defined.

# Global `AuthProvider` Bean
The application might define a single Spring bean of type `me.ehp246.aufrest.api.rest.AuthProvider` that applies globally to all `@ByRest` interfaces that have the scheme set to `DEFAULT`. For each request made by these interfaces, Auf REST calls the bean for the value of Authentication header passing in the `RestRequest` as the parameter. The returned value is set to the header **as is** for the request with no further processing.

The bean is called once for each request, i.e., each invocation of a method on an interface.

If there is no bean of the `AuthProvider` type, or if the returned string value is null, the request will not have Authentication header.

The global bean only applies to the interfaces that have scheme at `DEFAULT`.

The following is an example of an `AuthProvider` bean that implements Basic Auth for an endpoint only for the first call:

```java
@Bean
public AuthProvider authProvider() {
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

# Per Interface
`@ByRest` allows an application to specify Authorization scheme on a per-interface basis. The following are a few examples for common use cases. For the details, refer to the JavaDoc of `me.ehp246.aufrest.api.annotation.ByRest`.

## Basic Auth
To call a REST endpoint that requires HTTP Basic Auth, annotate the interface as below:

```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.BASIC, value = { "${username}", "${password}" }))
public interface Api {
    ...
}
```
For `BASIC` scheme, the `value` should be two plain-text strings, the first the user name, the second the password. The framework will encode the string according to HTTP specification before setting it as the value.

While the `value` does take hard-coded strings, it's probably a good idea to use Spring placeholders and have the username and password configured by Spring.

## Bearer Token

For an endpoint that requires Bearer token authentication, annotate the interface as below:
```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.BEARER, value= "${api.token}"))
public interface Api {
    ...
}
```

I.e., set `scheme` to `BEARER`, `value` straight toke string with no prefix. The framework will append necessary prefix to the value.

When specifying `@Auth` attribute, `@Auth.scheme` defaults to `BEARER` and can be omitted. I.e.,
```java
@ByRest(value = "${api.url}", auth = @Auth("${api.token}"))
public interface AuthProxy {
    ...
}
```

Note the above is different from un-specified `@Auth` such as:
```java
@ByRest(value = "${api.url}")
public interface Api {
    ...
}
```
Un-specified `@Auth` has its `scheme` set to `DEFAULT`. See [here](#Default) for details on the default behavior.

## Simple

If the application wishes to provide a value for Authentication header directly with no processing from the framework, it should set `@Auth.scheme` to `SIMPLE`:

```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.SIMPLE, value = "${api.auth}"))
public interface Api {
    ...
}
```

For `SIMPLE` scheme, the framework takes the first, and only the first, string and sets it to the header **as is** without any changes. Additional values are ignored.

## Default
The default behavior, that is if the interface does not specify an `@Auth` value or has `@Auth.scheme` set to `DEFAULT`, is to follow the optional `AuthProvider` bean. See [here](#AuthProvider) for details on how Authentication header is handled at application/global scope. The following are examples of interfaces using the global provider:

```java
@ByRest(value = "${api.url}")
public interface Api {
    ...
}
```

```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.DEFAULT, value = ""))
public interface Api {
    ...
}
```
In this case, `value` is ignored.

# Per Method

A method of `@ByRest` interface can be annotated via `@OfMapping` to specify a Spring bean as the explicit header provider for the method. E.g.,:

```java
@ByRest("${api.url}")
interface Api {
    @OfMapping(authProvider = "authOnInvocation")
    void delete(String id);
}
```

If specified, the named bean must exist and of `me.ehp246.aufrest.api.rest.InvocationAuthProvider` type. For each invocation of the method, Auf REST will call the bean passing in a `me.ehp246.aufrest.api.spi.Invocation` object for the value of the header.

# Argument Passing

If the application wishes to bind the header value to an invocation argument, it can apply `@AuthHeader` annotation on a single method parameter. The annotation indicates to Auf REST to use the `toString` value of the argument for Authorization header. E.g.,

```java
@ByRest("${api.url}")
public interface Api {
    void get(@AuthHeader String basic);
}
```
The string value is set to the header as-is. If the string value is `null`, the framework will NOT set Authorization.

Only the first annotated parameter is accepted. The rest, if any, are ignored.

This binding is of the highest priority. Its value overwrites all the above.
