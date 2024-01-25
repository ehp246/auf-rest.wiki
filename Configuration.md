The library supports the following Spring application configuration properties.

# Connect Timeout

```
me.ehp246.aufrest.connect-timeout
```
The property defines, in [ISO 8601 Duration](https://en.wikipedia.org/wiki/ISO_8601#Durations) standard, how long to wait for a connection to a domain host. 

The value is passed to the HttpClient builder. See the details [here](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.Builder.html#connectTimeout(java.time.Duration)).

The default is no timeout.

# Response Timeout
```
me.ehp246.aufrest.response-timeout
```
The property defines, in ISO 8601 Duration standard, how long to wait for a response on a request. 

See the details [here](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html#timeout(java.time.Duration)).

The default is no timeout.

## Example
The following sets both values to 30 seconds.
```
me.ehp246.aufrest.connect-timeout=PT30S
me.ehp246.aufrest.response-timeout=PT30S
```

# REST Logger
The library comes with a built-in request/response logger, `me.ehp246.aufrest.api.rest.RestLogger`, that is targeted at text-based HTTP payloads. It's turned off by default. To turn this logger on, set the following:
```
me.ehp246.aufrest.restlogger.enabled=true
```

By default, `Authorization` header is masked by the logger. To customize the headers to mask, follow this example: 

```
me.ehp246.aufrest.rest-logger.masked-headers=accept, authorization, content-length
```

Header names are case-insensitive.

Note once the property is set, the default masking no longer applies. I.e., `Authorization` needs to be included explicitly to have it masked.

REST Logger is built on top of SLF4J. An actual logger implementation, e.g., Apache Log4J, should be provided by the application.
