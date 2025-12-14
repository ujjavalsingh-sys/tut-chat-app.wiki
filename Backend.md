# Microservice architecture
A chat app needs several services, like messaging, users, etc. Each of these can be designed as a microservice allowing for scalability, parallel development, etc. To create this architecture in Java, we do the following -

1. `chat-app`: Create a top-level Maven project as a parent container for all our microservices.
2. `chat-service`, `user-service`, etc: Create child Maven Modules for each microservice.
3. `ChatServiceApplication`, `UserServiceApplication`: Sprint Boot applications.

![java-service-class-diagram.jpg](https://github.com/ujjavalsingh-sys/tut-chat-app/blob/main/assets/java-service-class-diagram.jpg)

# Spring Terminology
- **Spring**: Java framework for build enterprise grade applications.
- **Spring Boot**: Framework built on top of Spring to reduce lots of boilerplate code by providing - 
  1. `AutoConfiguration`: Dependencies like Hibernate, JPA, etc. are configured right from pom.xml.
  2. Easy REST Endpoint creation: Annotations like `@RestController`, `@GetMapping`, etc. simplify endpoint definition.
  3. Embedded Tomcat server: This removes need for another server solution.
  4. Easy Deployment: Applications can be packaged as JAR files and deployed to cloud environments.
  5. Microservice-based architecture: using child modules for creating independent, modular services. Modularity comes via layers like Controller, Service, Repository, Entity and Database segregation.

- **Spring MVC**: Framework build on top of Spring for providing model, view and controller architecture to web apps. We won't be using this - only Spring Boot.
