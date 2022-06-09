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
    - Command Line Runner with methods to test and _JavaFaker_
    - @Service, @CrudRepository JPA 2.0, @Component




## New tools

   - Define a `n:m` relationship with:
     - @Entity `borrow`
       - `book` `1:n` `borrow` `n:1` `user` 
     - Tools per class 
       - `getUUID`, spring [doc](https://docs.spring.io/spring-integration/api/org/springframework/integration/util/UUIDConverter.html) 
       - **Audit**, as a Abstract class, [example](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/example9/src/main/java/com/example/example9/AuditLibrary.java)
       - JavaFaker 
       - DTO, Data Transfer Object :
         - **Data Transfer Object** [DTO](https://en.wikipedia.org/wiki/Data_transfer_object) _is an object that carries data between processes._ 
         - [Martin Fowlwer's article](https://martinfowler.com/eaaCatalog/dataTransferObject.html) 
       - Create QR
       - JPQL : [Java Persistence/JPQL](https://en.wikibooks.org/wiki/Java_Persistence/JPQL)  
     - Inherence: 
       - [Inherence](https://en.wikibooks.org/wiki/Java_Persistence/Inheritance), [Inheritance for a JPA Entity](https://docs.oracle.com/cd/E16439_01/doc.1013/e13981/cmp30cfg016.htm) and [Interface](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html)
       - Study [inherence and JPA](https://github.com/AlbertProfe/cifojava2022-6/wiki) repository **cifojava2022-6**

              @MappedSuperclass
              //not @Entity
              public class Book{

                 @Id
                 //private long bookId;
                 private UUid bookId;
                 private String title;
                 // constructor, getters, setters
               }
  
        
               @Entity
               public class BookItem extends Book{
               @Id
               private long bookItemId;
               private boolean isLost;
               // constructor, getters, setters 
               }

   - UML back-end, done by [draw.io](https://docs.spring.io/spring-integration/api/org/springframework/integration/util/UUIDConverter.html)
     - _Tentative_ draft-UML to study and to start working:

       ![UML](https://github.com/AlbertProfe/cifojava2022-images/blob/2389ae129f0587c8fe195a73b25fc065650d00db/library_javacifo_2022-3.png)   
   
  
## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/d53949e289ca71bb148c114925e79bd7e6bd2ce6) : basic project from `library2` and `library3` 
   - Tree project

     ![UML](https://github.com/AlbertProfe/cifojava2022-images/blob/4b5d7297bb9300da95ead97a11cc24d66df33415/2022-06-02%2012_16_43-Window.png)  
   - [version 1.1](https://github.com/AlbertProfe/cifojava2022-3/tree/f4ac3d591bbd12b05728f184f19c871e7741a041) : basic project from `library2` and `library3` with ddd, `domians`
