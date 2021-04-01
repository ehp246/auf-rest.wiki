The framework manages HTTP Authentication header in a special manner. It offers the application an API to the header on three levels: per invocation, per interface, and application global. All are optional. These three APIs have descending priority order. I.e., per-invocation value overwrites per-interface value. Per-interface overwrites application global.

# @AuthHeader

Applied to a method parameter, the annotation indicates to the framework to use the `toString` value of the argument for Authorization header. E.g.,
```java
@ByRest("${api.url}")
public interface AuthProxy {
    void get(@AuthHeader String basic);
}
```
The string value is set to the header as-is. This value is of the highest priority. It overwrites all the following.

If the string value is `null`, the framework will NOT set Authorization regardless the following.


# Per Interface
`@ByRest` allows an application to specify Authorization scheme on the endpoint on a per-interface basis.

## Basic Auth
To call a REST endpoint that requires HTTP Basic Auth, annotate the interface as below:

```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.BASIC, value = { "${user}", "${password}" }))
public interface AuthProxy {
    ...
}
```
For `BASIC` scheme, the `value` should be two plain-text strings, the first the user name, the second the password. The framework will encode the string according to HTTP specification before using it as the value.

While the `value` does take hard-coded strings, it's probably a good idea to use Spring placeholders and have the username and password configured by Spring.

## Bearer Token

For an endpoint that requires Bearer token authentication, annotate the interface as below:
```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.BEARER, value= "${api.token}"))
public interface AuthProxy {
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
public interface AuthProxy {
    ...
}
```
Un-specified `@Auth` has its `scheme` set to `DEFAULT`. See [here](#Default) for details on the default behavior.

## Simple

If the application wishes to provide a value for Authentication header directly with no processing from the framework, it should set `@Auth.scheme` to `SIMPLE`:

```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.SIMPLE, value = "${api.auth}"))
public interface AuthProxy {
    ...
}
```

For `SIMPLE` scheme, the framework takes the first, and only the first, string and sets it to the header **as is** without any changes. Additional values are ignored.

## Default
The default behavior, that is if the interface does not specify an `@Auth` value or has `@Auth.type` set to `DEFAULT`, is to follow the optional AuthProvider bean. See [here](#AuthProvider) for details on how Authentication header is handled at application/global scope. The following are examples of interfaces using the global provider:

```java
@ByRest(value = "${api.url}")
public interface AuthProxy {
    ...
}
```

```java
@ByRest(value = "${api.url}", auth = @Auth(scheme = Scheme.DEFAULT, value = ""))
public interface AuthProxy {
    ...
}
```
In this case, `value` is ignored.

# AuthProvider
The application can optionally define a Spring bean of type `me.ehp246.aufrest.api.rest.AuthProvider` that applies globally to all `@ByRest` interfaces that have the scheme set to DEFAULT. For each request made by these interfaces, the framework calls the bean for the value of Authentication header passing in the `RestRequest` as the parameter. The returned value is set to the header **as is** for the request with no further processing.

The bean is called once for each request, i.e., each invocation of a method on an interface.

If there is no bean of the type, or if the returned string value is null, the request will not have Authentication header.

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