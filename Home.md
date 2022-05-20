Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects

## Spring Boot Library

* Preliminary works:
  * Create project on [Spring Init](https://start.spring.io/)
  * [Images](https://drive.google.com/drive/folders/1H054CjFFY5EIHlBP7T08s2HilS8RnnHR?usp=sharing), step-by-step to create project
  * [Lombok](https://projectlombok.org/) to make entities simplier
  * [Java-Faker](https://github.com/DiUS/java-faker) to create _entities_ 
  * Be careful with **devtools**!! 
    ` You must go to settings and mark it, CTRL+ALT+S
     on Advanced Settings: Allow Auto-make`
  * Very simple project: **no database**, `@BookService` with an `ArrayList<Book> books` where _books_ are stored
  * `@RestController` and `@Controller` to publish JSON data and an HTML web with _Thymeleaf_
* [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/d9af131064c4c47ef9797c09e53cbc6b48023746) : spring boot executions, api REST and web

## Spring Boot Library1

- Base project:
  - API REST **Read** CRUD
  - DATABASE H2
  - Command Line Runner with methods to test
  - Postman to test API REST, [Postman web](https://www.postman.com/)
  - @Entity. @RestController, @Service, @CrudRepository, @Component
  - Application.properties
  - POM
* [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : CRUD just `operation Read`
* [version 1.1](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : CRUD add `operation Create`
* [version 1.2](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : CRUD add `operation Delete`
* [version 1.3](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : CRUD add `operation Update`
* [version 1.4](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : add `Swagger` to project, [swagger web](https://swagger.io/tools/swaggerhub/)



## Spring Boot Library2

- Base project:
  - Library1
  - Two entities related `@OneToMany`, that is, `1:n` 

## Spring Boot Library3

- Base project:
  - Library2
  - Two/Three entities related `@ManyToMany`, that is, `n:m` 

## Spring Boot Library4

- Base project:
  - Library3
  - Inherence and Interficies
