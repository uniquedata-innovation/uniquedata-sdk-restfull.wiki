
## 🚀 **Getting Started**  

### **Using Simple Mode**  

If you don’t use **Spring Boot**, you can retrieve the API client manually:  

```java
public class Main {
    public static void main(String[] args) {
        ExampleApi exampleApi = UniqueDataRestFull.getApi(ExampleApi.class);
        TestResponseBodyDto response = exampleApi.save(new TestRequestBodyDto("Hello", 123));
        System.out.println(response);
    }
}
```

---

### **Using with Spring Boot**  

If your project is **Spring Boot-based**, simply scan the framework:  

```java
@SpringBootApplication
public class Application {
    public static void main(final String[] args) {
        UniqueDataRestFull.scan(Application.class);
        SpringApplication.run(Application.class, args);
    }
}
```

Inject and use:  

```java
@Component
public class MyComponent implements CommandLineRunner {

    @Autowired
    private ExampleApi exampleApi;

    @Override
    public void run(String... args) {
        TestResponseBodyDto response = exampleApi.save(new TestRequestBodyDto("Hello", 123));
        System.out.println(response);
    }
}
```

---