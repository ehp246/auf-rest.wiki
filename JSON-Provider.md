As of now Jackson is the only JSON provider used during development and testing. Jackson's core and databind modules are required at the runtime. 

During application boot-up the library looks for an `ObjectMapper` bean in Spring's application context. This bean is required by the library. It should be provided either by Spring or by the application. Spring Boot usually registers one if Jackson is on the class path which will be used by the librarry. 

An option to define the bean is by the following:
```java
@Import(me.ehp246.aufjms.api.spi.JacksonConfig.class)
```
