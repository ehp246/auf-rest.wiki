The annotation turns on the capability of the library. It enables class-path scanning of `@ByRest` interfaces and registers them as injectable Spring beans. As the Enable annotations from Spring Boot, it's usually applied to the application class as below:

```java
@EnableByRest
@SpringBootApplication
class ApiApplication {
    public static void main(final String[] args) {
        SpringApplication.run(ApiApplication.class, args);
    }
}
```

The library, by default, scans for `@ByRest` interfaces in the same package and sub-packages of the annotated class. Use `scan` element to specify packages to be scanned explicitly.