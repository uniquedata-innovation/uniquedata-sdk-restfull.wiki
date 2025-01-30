## 📖 UniqueDataRestFullClient Wiki
`by UniqueData Innovation company from Brazil`

## 🔹 **Introduction**  

**UniqueDataRestFullClient** is a Java framework inspired by Feign, designed to speed up the development of HTTP integrations in Java projects. It provides **automatic authentication**, **interceptor customization**, and **object-oriented request handling**, making API consumption easier.

---

## 📥 **Installation**  

### Maven Dependency  

```xml
<dependency>
  <groupId>br.com.uniquedata-restfull-sdk</groupId>
  <artifactId>uniquedata-restfull-sdk</artifactId>
  <version>0.0.1-SNAPSHOT</version>
</dependency>
```

### System Requirements  
- **Java 17+**  

---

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

## 🔐 **Authentication**  

### **Bearer Token**  

Enable automatic authentication with `@AutoAuthentication`:  

```java
@AutoAuthentication(
    autoRecover = true,
    type = AuthType.BEARER_TOKEN,
    authenticate = @Authentication(
        enabled = true,
        fullUrlAuth = "https://localhost:9095/auth",
        credentialJsonEnvironmentVariable = "MY_CREDENTIAL_ENV",
        typeClassCredential = CredentialDto.class
    ),
    interception = @Interception(enabled = true, expireInMilliseconds = 60_000)
)
public interface AuthenticatedApi {}
```

> **Set environment variable:**  
> `export MY_CREDENTIAL_ENV="{\"clientId\": \"123\", \"secret\": \"xyz\"}"`

---

### **Bearer with Form-data**  

Use `@RestFullField` for form-data authentication:  

```java
public class CredentialDto {
    @RestFullField("client_id") private String clientId;
    @RestFullField("grant_type") private String grantType;
}
```

---

## ⚡ **Interceptors**  

Interceptors allow **automatic header injection** and **request customization**:  

```java
@Interception(
    enabled = true,
    expireInMilliseconds = 120_000,
    additionalHeaders = {
        @AdditionalHeader(headerName = "User-Agent", headerValue = "CustomAgent/1.0"),
        @AdditionalHeader(headerName = "Accept-Language", headerValue = "en-US")
    }
)
```

---

## 🌐 **Making HTTP Requests**  

### Example GET/POST/DELETE  

```java
@UniqueDataRestFullClient(baseUrl = "https://api.backend.com")
public interface ExampleApi {

    @UniqueDataRestFullGet("/v1/products")
    List<ProductDto> getProducts(@RestFullParam("limit") int limit);

    @UniqueDataRestFullPost("/")
    ProductDto save(@RestFullBody ProductRequestDto requestBody);
    
    @UniqueDataRestFullDelete("/{id}")
    void delete(@RestFullPathVar("id") String id);
}
```

---

## 🏗 **Passing Objects as Parameters**  

```java
@UniqueDataRestFullGet("/filters")
TestResponseBodyDto filtersByObject(@RestFullParamToObject FiltersDto filters);
```

---

## 🔖 **Annotations Reference**  

### **Basic Annotations**
- **@RestFullBody** → Sends JSON body  
- **@RestFullFormData** → Sends form-data key-value  
- **@RestFullMapToFormData** → Maps `Map<String, Object>` to form-data  
- **@RestFullParam** → Adds URL parameters  
- **@RestFullPathVar** → Adds path variables  

### **Advanced Annotations**
- **@RestFullObjectToParam** → Maps an object to URL parameters  
- **@Bearer** → Marks the field that stores the token  
- **@ExpireDate** → Marks the field that stores the expiration date  

---

## ⚙️ **Configuration**  

You can **select the HTTP client** via properties:

```properties
uniqueDataRestFull.client.type=quarkus
```

Planned support:
✅ **Spring WebClient** (default)  
🔄 **Quarkus REST Client**  
🔄 **Apache HttpClient**  

---

## 📜 **License**  
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---