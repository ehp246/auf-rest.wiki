To receive request/response events, an application can define Spring beans of `me.ehp246.aufrest.api.rest.RestListener` type. Multiple beans are supported. The invocation order is specified by Spring's `org.springframework.core.annotation.Order`.

# onRequest

The listener will be invoked right before the HTTP request is made.

# onResponse

The listener will be invoked right after a HTTP response is received. It applies only after a response is received regardless the status code.

# onException

The listener will be invoked when a checked exception happens after a request is sent but before a response is received. The event only applies to checked exceptions.