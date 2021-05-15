To receive request/response events, application can define Spring beans of `me.ehp246.aufrest.api.rest.ByRestListener` type. Multiple beans are supported. The invocation order is not promised.

# onRequest

The listener will be invoked right before the HTTP request is made.

# onResponse

The bean will be invoked right after a HTTP response is received. It applies only after a response is received.

# onException

The listener will be invoked when a checked exception happens after a request is sent but before a response is received. The event only applies to checked exceptions.