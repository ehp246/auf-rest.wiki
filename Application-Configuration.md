The library supports the following Spring application configuration properties.

# Connect Timeout

```
me.ehp246.aufrest.connectTimeout
```
It defines, in [ISO 8601 Duration](https://en.wikipedia.org/wiki/ISO_8601#Durations) standard, how long to wait for a connection to a domain host. 

The value is passed to the HttpClient builder. See the details [here](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.Builder.html#connectTimeout(java.time.Duration)).

The default is no timeout.

# Response Timeout
```
me.ehp246.aufrest.responseTimeout
```
It defines, in ISO 8601 Duration standard, how long to wait for a response on a request. 

See the details [here](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html#timeout(java.time.Duration)).

The default is no timeout.

# Example
The following sets both values to 30 seconds.
```
me.ehp246.aufrest.connectTimeout=PT30S
me.ehp246.aufrest.responseTimeout=PT30S
```