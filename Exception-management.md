# Exception management
The framework throws only `RuntimeException`. If a checked exception is raised during an invocation, e.g., response timeout, the framework wraps it in a `RuntimeException`. 

If a response is received for an invocation and its status code is equal or larger than 300, the invocation aborts by throwing a `me.ehp246.aufrest.api.exception.UnhandledResponseException` which provides access to request and response objects. See its Javadoc for details. This process does not apply to methods that declare `HttpResponse` return. See [here](#return-type) for details. 