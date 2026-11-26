## 30-day learning roadmap

1. Week 1 — Java fundamentals
    
    - [x] Variables, data types and operators.
        
    - [x] Conditions, loops and methods.
        
    - Classes and objects.
        
    - OOP: inheritance, encapsulation, abstraction and polymorphism.
        
    - Interfaces, collections and exception handling.
    
	- Repository pattern for where Data comes from like caching or DB or other. And swappable DB. Instead of service talking directly to DB it talks through repository
	- Factory pattern like Python OOP
	- Singleton pattern
	- Dependency Injection and Spring framework provides mechanism for DI
	- Strategy Pattern like python OOP
	- Observer pattern for publishing events like Rabbit MQ
	- Builder pattern alternative of named parameters in constructor for build one step at a time
	- Adapter pattern for connecting third party services
	- Decorator pattern for like a wrapper modifying behavior like python OOP
	- Circuit breaker pattern for fail safe if third party services fail
	- CQRS (Command Query Responsibility Segregation). Reading and writing data are separate when they solve a real problem
        
    
2. Week 2 — Spring Boot fundamentals
    
    - Spring Framework vs Spring Boot.
        
    - Dependency Injection and IoC.
        
    - Beans and annotations.
        
    - Controllers, services and repositories.
        
    - REST API development.
        
    - Request parameters, path variables and request bodies.
        
    
3. Week 3 — Backend development
    
    - PostgreSQL or MySQL.
        
    - Spring Data JPA and Hibernate.
        
    - Entity relationships.
        
    - DTOs and validation.
        
    - CRUD operations.
        
    - Exception handling.
        
    
4. Week 4 — Flutter integration
    
    - Authentication and authorization.
        
    - Spring Security basics.
        
    - JWT authentication.
        
    - CORS configuration for Flutter Web.
        
    - Connecting Flutter using HTTP.
        
    - Testing and debugging the complete application.****

5. **`Optional`:** the functional alternative to null checks, and Dart’s `?.` / `??` compared.
6. **`CompletableFuture`:** Java’s version of Dart’s `Future`, built entirely on these interfaces.

---

Java more to learn

1. Generics & Enums
2. Thread management, null safety
3. Optional (in java 8+ features)
4. Date and Time API (LocalDate, LocalTime, LocalDateTime, DateTimeFormatter, Duration & Period)
5. Java Records
6. Builder as a Replacement of Named parameters in Java

Suppose we have a method that accepts several configuration options.

Instead of passing many positional arguments, we can use a Builder Pattern.

```Java
public class User {

    private String name;
    private int age;
    private String role;

    public static class Builder {

        private String name;
        private int age;
        private String role = "user";

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder role(String role) {
            this.role = role;
            return this;
        }

        public User build() {
            User user = new User();
            user.name = this.name;
            user.age = this.age;
            user.role = this.role;
            return user;
        }
    }
}
```

Usage, notice how readable this is:

```Java
User user = new User.Builder()
        .name("Nazmul")
        .age(24)
        .role("admin")
        .build();
```

You can also omit optional configuration:

```Java
User user = new User.Builder()
        .name("Nazmul")
        .age(24)
        .build();
```

The default role remains `"user"`.

This is not actual named arguments. It's an object-construction pattern that provides similar readability.


