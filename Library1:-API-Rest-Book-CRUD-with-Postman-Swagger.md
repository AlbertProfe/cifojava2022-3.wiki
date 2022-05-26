Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects: Library1

## Base project

- Base project:
  - POM
  - API REST **Read** CRUD
  - DataBase H2
  - Application.properties
  - Command Line Runner with methods to test
  - Postman to test API REST, [Postman web](https://www.postman.com/)
  - @Entity, @RestController, @Service, @CrudRepository JPA 2.0, @Component

## New tools

- New tools:
  - All `CRUD` operations: Create, Read, Update, Delete
    - [Interface CrudRepository<T,ID>](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/CrudRepository.html) 
![CrudRepository](https://drive.google.com/uc?id=18bRKv5MkQ9N7DwlnlsmapeNi0jCLS6aS)
  - [Defining Query Methods](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.query-methods.details):
    - By **deriving** the query from the method name directly.
    - By using a manually defined query. 
  - `Optional` [container](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html): A container object which may or may not contain a non-null value. _If a value is present_, `isPresent()` will return **true** and `get()` will return the **value**.
    - [26 Reasons Why Using Optional Correctly Is Not Optional](https://dzone.com/articles/using-optional-correctly-is-not-optional) 
  - `ResponseEntity`: [Extension](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) of [HttpEntity](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/HttpEntity.html) that adds an [HttpStatus](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/HttpStatus.html) **status code**. Used in `RestTemplate` as well as in `@Controller` methods.
  - `Annotations`: 
     - @RestController
     - @RequestMapping("api")
     - @Autowired 
     - @GetMapping("books")
     - @PostMapping(path = "addBook", consumes = "application/json" )
     - @RequestBody Book book
     - @DeleteMapping ("/deleteBook")
     - @PathVariable Long id
     - @PostMapping("/replaceBook/{id}")
  - Operations CRUD:
    - CRUD: 

     ![Crud](https://drive.google.com/uc?id=1gLzoF-F2RaWxdukWzmvB38QD_iPYLphl) 
  - Endpoints:
    - GET: http://localhost:8080/api/books

     ![Get](https://drive.google.com/uc?id=1wvfHKwgGjH7sQ_vSskaYUOYIelkm22Qf)
    - POST: http://localhost:8080/api/addBook

     ![Post](https://drive.google.com/uc?id=1D10FvnbrS4hFCorwDO5BmDp7X8jLawVD)
    - DELETE: http://localhost:8080/api/deleteBook?id=89

     ![Delete](https://drive.google.com/uc?id=15bt31pHLJQr7_dxdjLdO17DLoF8iKzp1)
- UPDATE: http://localhost:8080/api/updateBook/90

     ![Update](https://drive.google.com/uc?id=1kBabsaJfOj8q9uMA7YidRN-ydVjqicmd)

## Versions 

* [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/881e0def7ef4b6b3d7d4fb56c373d96d77a79d63) : CRUD `operation Read`, basic project

* [version 1.1](https://github.com/AlbertProfe/cifojava2022-3/tree/4a284d0a830a5cc16f6ece747442b585db8b8c90) : CRUD `operation Create`
  * `Optional` Container
  * @RequestBody **Book book**
  * @PostMapping(path="addBook", consumes = "**application/JSON**") and others
* [version 1.2](https://github.com/AlbertProfe/cifojava2022-3/tree/debb107da18650d0c67bf552c26716a684088db2) : CRUD `operation Delete`, `Optional`, `ResponseEntity` and others
    * @DeleteMapping("deleteBook")
    * @RequestParam Long id
    * `ResponseEntity.accepted().body(bookFound.get()); `

* [version 1.3](https://github.com/AlbertProfe/cifojava2022-3/tree/c0be8170c73e4a70141ab06e833ce093d02c9e72) : CRUD `operation Update` title, `Optional`, `ResponseEntity` with `Headers` and others
   *  @PutMapping("/updateBook/{id}")
   *  @PathVariable Long id
   *  `HttpHeaders headers = new HttpHeaders();`

* [version 1.4](https://github.com/AlbertProfe/cifojava2022-3/tree/e8c7e40473ce8d5bb21811746e35cc70e0a96c33) : add `Swagger` to project, [swagger web](https://swagger.io/tools/swaggerhub/) and **refactor**
  * [URL swagger](http://localhost:8080/swagger-ui.html) : `http://localhost:8080/swagger-ui.html`
  * Java Version and dependencies 

>             <properties>
>                        <java.version>11</java.version>
>             </properties>

>           
>             <!-- https://mvnrepository.com/artifact/io.springfox/springfox-swagger2 -->
>             <dependency>
> 	                 <groupId>io.springfox</groupId>
> 	                 <artifactId>springfox-swagger2</artifactId>
> 	                 <version>2.9.2</version>
>             </dependency>

>             <!-- https://mvnrepository.com/artifact/io.springfox/springfox-swagger-ui -->
>             <dependency>
> 	                <groupId>io.springfox</groupId>
> 	                <artifactId>springfox-swagger-ui</artifactId>
> 	                <version>2.9.2</version>
>             </dependency>


  * Annotation: @EnableSwagger2 in Main
  * application.properties:

             > spring.mvc.pathmatch.matching-strategy=ant-path-matcher

  * java class config:

     `import org.springframework.context.annotation.Bean;`
     `import org.springframework.context.annotation.Configuration;`
     `import springfox.documentation.builders.PathSelectors;`
     `import springfox.documentation.builders.RequestHandlerSelectors;`
     `import springfox.documentation.spi.DocumentationType;`
     `import springfox.documentation.spring.web.plugins.Docket;`
     `import springfox.documentation.swagger2.annotations.EnableSwagger2;`

    `@EnableSwagger2`
    `@Configuration`
    `public class SpringFoxConfig {`

    `@Bean`
    `public Docket api() {`
        `return new Docket(DocumentationType.SWAGGER_2).select().apis(RequestHandlerSelectors.any())`
                `.paths(PathSelectors.any()).build();`
        `}`
    `}`