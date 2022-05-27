Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects: Library2

## Base project

- Base project:
  - POM
  - API REST Book
  - DataBase H2: `Library2`
    -  [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that `UPDATE`) in `application.properties`
  - Application.properties
  - Command Line Runner with methods to test
  - Swagger: [URL swagger](http://localhost:8080/swagger-ui.html) : http://localhost:8080/swagger-ui.html
  - @Entity, @RestController, @Service, @CrudRepository JPA 2.0, @Component

## New tools

  - `Author` @Entity
  - `1:n` relationship: unidrectional or bidirectional
  - Annotations:
    - @OneToMany  
    - @ManyToMany
    - @JoinColumn
   - [JUnit Jupiter](https://junit.org/junit5/) to test
     - ItellJIdea plug-in JUnit in action :

       ![JUnit Jupiter](https://drive.google.com/uc?id=1iodXoOUfc7wkK-oeYJGt4PjKr7ps_M-3)
     - Maven Dependency: [link junit-jupiter-api/5.9.0-M1](https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-api/5.9.0-M1)

                `<!-- https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-api -->`
                       `<dependency>`
                       `<groupId>org.junit.jupiter</groupId>`
                       `<artifactId>junit-jupiter-api</artifactId>`
                       `<version>5.9.0-M1</version>`
                       `<scope>test</scope>`
                `</dependency>`

## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/87b651b003f73365f9c8ecadfc81ac3740b40d03) : basic project:

  - Author and Book @Entity wiht basic CRUD operations (Read and Create)
  - without assigning `Author <1:n> Book`
  - ~~**bug** : `dob` parsing wrong to H2-DB~~ => just a typo _dof_ instead of _dob_ in `constructor`
  - **BE CAREFUL** : 
      - infinite recuresion is running so ... `@Jsonignore` besides `@ManyToOne` [(1)](https://stackoverflow.com/questions/17445657/hibernate-onetomany-java-lang-stackoverflowerror)
      - also in `toString` so write it without `author` [(2)](https://github.com/projectlombok/lombok/issues/2255)

- [version 1.1](https://github.com/AlbertProfe/cifojava2022-3/tree/a595dc5091a5da200463d32bab765c93ddcbed24) : tests done by `JUnit` and `Swagger`
  - assign `Book > Autor` and `Author > Book`
  - **study this problems** : 
    - [save books from aiuthor without authorId](https://drive.google.com/drive/folders/1L9iBRfn905Mii9knDRPd9DAfft7C0PGv?usp=sharing)
    - [save author-book from REST ](https://drive.google.com/drive/folders/1zF2wzHDeNm2XxKfSXS11HI2sgMx6OUii?usp=sharing)
  - @Jsonignore in @ManyToOne author attribute's book to **avoid** `Infinite Recursion`
  - Execution `1:n` **Bidirectional**

    ![onetomany](https://drive.google.com/uc?id=1S6DiNKJkFCrI5oMF_WAphrYvalcibT5C)

- [version 1.2](https://github.com/AlbertProfe/cifojava2022-3/tree/5b17db1bba7a81711c65a9db10c6a7a27c791780) : refactor and ddd (domains) 
  - refactor to DDD,domains

    ![onetomany](https://drive.google.com/uc?id=1_sZRKxtMZ4lG64mLbkhbhDii2VFbhchn)
  - responseEntity in action

    ![responseEntity](https://drive.google.com/uc?id=1lFKbZsPeZZpPD7tumLy0uBMZBUbk37Zg)
  - all CRUD book methods impplemented 

    ![bookRestController](https://drive.google.com/uc?id=1hePytPcKLCTokv-IrYvovDw1GyfS6FVN)


[Check this: offcial repo book JPA](https://spring.io/projects/spring-data-jpa#samples)