Auf REST requires a Jackson's ObjectMapper at runtime under the bean name of '`aufRestObjectMapper`'. 

It tries to resolve this bean during startup:
1. First, it looks for a bean with the name: 'aufRestObjectMapper'. If found, the definition will be used.
1. If no 'aufRestObjectMapper' is found, it looks for a bean named 'objectMapper'. If found, this definition will be used for 'aufRestObjectMapper'. 
1. If no 'objectMapper' is found, the library will define a bean under the name of 'aufRestObjectMapper'.

With the above process, an application can customize the ObjectMapper specifically for Auf REST as below:
```java
@Bean
public ObjectMapper aufRestObjectMapper() {
    return new ObjectMapper();
}
```
