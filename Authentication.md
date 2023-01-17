The library manages `Authorization` header outside of the API defined in [Headers](https://github.com/ehp246/auf-rest/wiki/Headers). 

The binding of the header is dicated by `me.ehp246.aufrest.api.rest.AuthScheme` value on `@ByRest.auth` for the interface.

# `DEFAULT`
In this case, `@ByRest` interfaces with `AuthScheme.DEFAULT` scheme depends on an optional Spring bean of type `me.ehp246.aufrest.api.rest.AuthProvider` to supply the header value. For each request made by these interfaces, Auf REST calls the bean for the header value passing in a `RestRequest` as the argument. The returned value is set to the header **as is** for the request with no further processing.

The bean is called once for each request, i.e., each invocation of a method on an applicable interface.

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
If there is no such bean of the `AuthProvider` type, or if the returned value is null, the request will not have the header.

The global bean, if exists, only applies to the interfaces that have scheme at `DEFAULT`.
This is the default value. 

# `NONE`
`AuthScheme.NONE` indicates no header should be set from the interface. It is meant for an interface to bypass `AuthProvider` bean explicitly. I.e., it is only revelent when there is a `AuthProvider` bean in the application context.

# `BASIC`
To call a REST endpoint that requires HTTP Basic Auth, annotate the interface as below:

```java
@ByRest(value = "${api.base} ", auth = @Auth(scheme = AuthScheme.BASIC, value = { "${username}", "${password}" }))
public interface Api {
    ...
}
```
For `AuthScheme.BASIC` scheme, the `value` should be two plain-text strings, the first the user name, the second the password. The library will encode the strings according to HTTP specification before setting it as the value.

While the `value` does take hard-coded strings, it's usually a good idea to use Spring property placeholders and have the username and password configured externally.

# `BEARER`
For an endpoint that requires Bearer token authentication, annotate the interface as below:
```java
@ByRest(value = "${api.base} ", auth = @Auth(scheme = AuthScheme.BEARER, value= "${api.token}"))
public interface Api {
    ...
}
```

I.e., set `scheme` to `AuthScheme.BEARER`, `value` straight toke string with no prefix. The library will append necessary prefix to the value.

When specifying `@Auth` attribute, `@Auth.scheme` defaults to `AuthScheme.BEARER` and can be omitted. I.e.,
```java
@ByRest(value = "${api.base} ", auth = @Auth("${api.token}"))
public interface Api {
    ...
}
```

Note the above is different from un-specified `@Auth` such as:
```java
@ByRest(value = "${api.base} ")
public interface Api {
    ...
}
```
Un-specified `@Auth` has its `scheme` set to `AuthScheme.DEFAULT`. See [here](#Default) for details on the default behavior.

# `SIMPLE`
If the application wishes to provide a value for Authentication header directly with no additional processing, it should set `@Auth.scheme` to `AuthScheme.SIMPLE`:

```java
@ByRest(value = "${api.base} ", auth = @Auth(scheme = AuthScheme.SIMPLE, value = "${api.auth}"))
public interface Api {
    ...
}
```

For `SIMPLE` scheme, the library takes the first, and only the first, string and sets it to the header **as is** without any changes. Additional values are ignored.

# `BEAN`
`AuthScheme.BEAN` allows an interface to set the value dynamically for each invocation and, at the same time, separate the Authentication logic to a dedicated Spring bean. 

For example, the client application needs to call an API with an API key. The API keys vary by account ids and are stored in a database. The lookup from account id to the key is done as such:
```java
public interface AccountRepository extends JpaRepository<Account, Long> {
    @AuthBean.Invoking
    default String getAuthHeader(Long accountId) {
        return "ApiKey " + this.findById(accountId).get().getApiKey();
    }
}
```

The proxy interface of the API can be annotated as such:
```java
@ByRest(value = "${api.base} ", auth = @Auth(scheme = AuthScheme.BEAN,
        value = { "accountRepository", "getAuthHeader" })
public interface Api {
    void post(@AuthBean.Param Long accountId, ...);
}
```

The first value, '`accountRepository`', specifies the target bean name, the second, '`getAuthHeader`', specifies the target method name.

For each invocation on `post`, the library invokes the target method on the bean passing in `@AuthBean.Param`-annotated arguments for the header value.

The library passes the `@AuthBean.Param` arguments directly to the target method. So the signature much match exactly. The method can return `null` which means the header will not be set. The returned value is converted to `String` by `Object::toString` and set as the header as-is.

# `@OfAuth`

If the application wishes to bind the header value to an invocation argument directly, it can apply `@OfAuth` annotation on a single method parameter. The annotation indicates to Auf REST to use the `toString` value of the argument for the header. 

E.g.,
```java
@ByRest("${api.base} ")
public interface Api {
    void get(@OfAuth String basic);
}
```
The string value is set to the header as-is. If the argument is `null`, no header will be set.

Only the first annotated parameter is accepted. 

This annotation is of the highest priority. It overwrites all the above.
