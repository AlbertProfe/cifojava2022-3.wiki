Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects

## Library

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

## Library1

- Base project:
  - POM
  - API REST **Read** CRUD
  - DataBase H2
  - Application.properties
  - Command Line Runner with methods to test
  - Postman to test API REST, [Postman web](https://www.postman.com/)
  - @Entity, @RestController, @Service, @CrudRepository JPA 2.0, @Component
- New tools:
  - All `CRUD` operations: Create, Read, Update, Delete
    - [Interface CrudRepository<T,ID>](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/CrudRepository.html) 
![CrudRepository](https://drive.google.com/uc?id=18bRKv5MkQ9N7DwlnlsmapeNi0jCLS6aS)
  - [Defining Query Methods](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.query-methods.details):
    - By **deriving** the query from the method name directly.
    - By using a manually defined query. 
  - `Optional` [container](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html): A container object which may or may not contain a non-null value. _If a value is present_, `isPresent()` will return **true** and `get()` will return the **value**.
  - `ResponseEntity`: [Extension](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) of [HttpEntity](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/HttpEntity.html) that adds an [HttpStatus](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/HttpStatus.html) **status code**. Used in `RestTemplate` as well as in `@Controller` methods.
  - `Annotations`: 
     - @RestController
     - @RequestMapping("api")
     - @Autowired 
     - @GetMapping("books")
     - @PostMapping(path = "addBook", consumes = "application/json" )
     - @RequestBody Book book
     - @DeleteMapping ("/deleteBook/{id}") 
     - @PathVariable Long id
     - @PostMapping("/replaceBook/{id}")
 - Endpoints:
   - GET: http://localhost:8080/api/books

     ![Get](https://drive.google.com/uc?id=1wvfHKwgGjH7sQ_vSskaYUOYIelkm22Qf)
   - POST: http://localhost:8080/api/addBook

     ![Post](https://drive.google.com/uc?id=1D10FvnbrS4hFCorwDO5BmDp7X8jLawVD)
* [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : CRUD `operation Read`, basic project
* [version 1.1](https://github.com/AlbertProfe/cifojava2022-3/tree/4a284d0a830a5cc16f6ece747442b585db8b8c90) : CRUD `operation Create`, `Optional`, @RequestBody **Book book**, @PostMapping(path="addBook", consumes = "**application/JSON**") and others
* [version 1.3]() : CRUD `operation Delete`, `operation Update`, `Optional`, `ResponseEntity` and others
* [version 1.4]() : add `Swagger` to project, [swagger web](https://swagger.io/tools/swaggerhub/)



## Library2

- Base project:
  - Library1
  - Two entities related `@OneToMany`, that is, `1:n` 

## Library3

- Base project:
  - Library2
  - Two/Three entities related `@ManyToMany`, that is, `n:m` 

## Library4

- Base project:
  - Library3
  - Inherence and Interficies
