# Microservice architecture
A chat app needs several services, like messaging, users, etc. Each of these can be designed as a microservice allowing for scalability, parallel development, etc. To create this architecture in Java, we do the following -

1. `chat-app`: Create a top-level Maven project as a parent container for all our microservices.
2. `chat-service`, `user-service`, etc: Create child Maven Modules for each microservice.

![java-service-class-diagram.jpg](https://github.com/ujjavalsingh-sys/tut-chat-app/blob/main/assets/java-service-class-diagram.jpg)