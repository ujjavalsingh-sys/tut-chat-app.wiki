# Microservice architecture
A chat app needs several services, like messaging, users, etc. Each of these can be designed as a microservice allowing for scalability, parallel development, etc. To create this architecture in Java, we do the following -

1. `chat-app`: Create a top-level Maven project as a parent container for all our microservices.
2. `chat-service`, `user-service`, etc: Create child Maven Modules for each microservice.
3. `ChatServiceApplication`, `UserServiceApplication`: Sprint Boot applications.

# Spring Terminology
- **Spring**: Java framework for build enterprise grade applications.
- **Spring Boot**: Framework built on top of Spring to reduce lots of boilerplate code by providing - 
  1. `AutoConfiguration`: Dependencies like Hibernate, JPA, etc. are configured right from pom.xml.
  2. Easy REST Endpoint creation: Annotations like `@RestController`, `@GetMapping`, etc. simplify endpoint definition.
  3. Embedded Tomcat server: This removes need for another server solution.
  4. Easy Deployment: Applications can be packaged as JAR files and deployed to cloud environments.
  5. Microservice-based architecture: using child modules for creating independent, modular services. 
- **Spring Boot layers** - 
  1. Controller: Define REST endpoints like "/api/messages"
  2. Service: Define business logic like `sendMessage`
  3. Entity: Defines a persistable, queryable Java object, like `User`, `Message`, etc.
  4. Repository: An interface derived from `JpaRepository` and wrapped around an Entity to provide methods for CRUD on the entity.
  5. DTO: Data Transfer Object refers to a Java class/record which is serialized/deserialized as POST content body payload.
  6. Config: SecurityConfig allows which URL types are allowed. E.g.: excluding `/h2-console/**` from CSRF check.
- **Spring MVC**: Framework build on top of Spring for providing Model, View and Controller architecture to web apps. We won't be using this - only Spring Boot.
- **JPA**: Java Persistence API is a specification for implementing ORM.
- **ORM**: Object Relational Mapping is a way to convert data between Java and Relational Database via object. It allows for direct manipulation of database directly via Java object.
- **Hibernate**: Framework implementing JPA to provide ORM support.
- **h2**: In-memory database; it is not persisted once server shuts down, but allows for quick development.
- **Maven**: A build automation tool for Java, specially dependency management (via `pom.xml`).

![java-service-class-diagram.jpg](https://github.com/ujjavalsingh-sys/tut-chat-app/blob/main/assets/java-service-class-diagram.jpg)

