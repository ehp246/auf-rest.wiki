Auf REST requires <a href='https://github.com/FasterXML/jackson'>Jackson's</a> ObjectMapper at runtime. 

It tries to resolve this dependency in following process:
1. First, it looks for a bean with the name: `aufRestObjectMapper`. If found, the bean will be used.
1. If no `aufRestObjectMapper` is found, it looks for default bean of `com.fasterxml.jackson.databind.ObjectMapper` type. If found, this instance will be used. 
1. If no bean is found, the library will instantiate a private instance to use.

With the above process, an application can customize `ObjectMapper` specifically for Auf REST as below:
```java
@Bean
public ObjectMapper aufRestObjectMapper() {
    return new ObjectMapper();
}
```
