Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects: Library4

## Base project

- Base project:
  - POM
  - `1:n` relationship: unidrectional or bidirectional
    - @Entity `book` and `List<Book>`
    - Author @Entity
  - `1:1` relationship 
    - `library` and `address` @Entity
  - `n:m` @Entity `book` and `library`
  - Annotations:
    - @OneToMany
    - @ManyToMany
    - @JoinColumn
    - @OneToOne
    - @ManyToMany
    - @JoinTable
  - Swagger: [URL swagger](http://localhost:8080/swagger-ui.html) : http://localhost:8080/swagger-ui.html
  - [JUnit Jupiter](https://junit.org/junit5/) to test
  - DataBase H2: `Library4`
    - [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that `UPDATE`) in `application.properties` 
    - Application.properties 
    - Command Line Runner with methods to test
    - @Service, @CrudRepository JPA 2.0, @Component




## New tools

   - `n:m` with `1:n` and `n:1`, with @Entity `borrow`
   - JavaFaker
   - Audit
   - Inherence and Interfaces
   - JPQL  
   - DTO
   - UML
     - Tentative UML to study:

       ![UML]( [library_javacifo_2022-3.png](https://github.com/AlbertProfe/cifojava2022-images/blob/b0af16a82af54d970c1c06d9cd2975b9a9847c47/library_javacifo_2022-3.png))   
        
  
## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/d53949e289ca71bb148c114925e79bd7e6bd2ce6) : basic project from `library2` and `library3` 
   - Tree project

     ![UML](https://github.com/AlbertProfe/cifojava2022-images/blob/4b5d7297bb9300da95ead97a11cc24d66df33415/2022-06-02%2012_16_43-Window.png)  
