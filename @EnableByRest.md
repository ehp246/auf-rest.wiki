The annotation turns on the capability of the library. It scans for `@ByRest` interfaces and registers them as injectable Spring beans. As with the Enable annotations from Spring Boot, it's usually applied to the application class as below:

```java
@EnableByRest
@SpringBootApplication
class ApiClientApplication {
    public static void main(final String[] args) {
        SpringApplication.run(ApiClientApplication.class, args);
    }
}
```

The library, by default, scans for `@ByRest` interfaces in the same package and sub-packages of the annotated class. Use `scan` element to specify packages to be scanned explicitly.