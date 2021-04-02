While it's designed to support multiple JSON providers, as of now Jackson is the one used during development and testing. Jackson's core and databind modules are required at the runtime. 

During application boot-up the framework looks for an `ObjectMapper` bean in Spring bean factory. Spring Boot will register one if Jackson is on the class path. So most of the time, this bean registered by Spring Boot will be used by the framework. This bean is required by the framework. It should be provided either by Spring or by the application.

If you would like to see additional providers supported, please file an issue. I'd be happy to add them.
