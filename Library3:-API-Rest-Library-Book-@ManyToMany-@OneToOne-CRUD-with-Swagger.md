Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects: Library3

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

  - `Library` and `Address` @Entity
  - `1:1` relationship
  - `n:m` [relationship](https://docs.jboss.org/hibernate/jpa/2.1/api/javax/persistence/ManyToMany.html): `inverse-side` or `owning-side`
     - Every @ManyToMany association has **two sides** and a **join table**:
       - the owning side
       - the **join table** for the relationship created 
         - the **join table** must be specified on the **owning side**. 
       - and the non-owning, or inverse, side.
     - If the association is bidirectional, either side may be designated as the owning side.
     - If the relationship is (not) bidirectional, the **non-owning side must use the mappedBy element of the @ManyToMany annotation** to specify the relationship field or property of the owning side. 
  - Annotations:
    - @OneToOne 
    - @ManyToMany
    - @JoinTable
  - Example **@ManyToMany** _bidirectional_:

           @Entity
           public class User{

           @ManyToMany
           @JoinTable(name = "USER_PRODUCT"
                  joinColumns = @JoinColumn(name = "USER_FK"),
                  inverseJoinColumns = @JoinColumn(name = "PRODUCT_FK"))
           public Set<Product> products




           @Entity
           public class Product {

           @ManyToMany
           @JoinTable(name = "USER_PRODUCT"
                 joinColumns = @JoinColumn(name = "PRODUCT_FK"),
                 inverseJoinColumns = @JoinColumn(name = "USER_FK"))
           public Set<User> users

 - Example **@ManyToMany** _unidirectional_:

           @Entity
           public class User{
           
           }
        
           @Entity
           public class Product {

           @ManyToMany
           @JoinTable(name = "USER_PRODUCT"
                 joinColumns = @JoinColumn(name = "PRODUCT_FK"),
                 inverseJoinColumns = @JoinColumn(name = "USER_FK"))
           public Set<User> users



 -  Example **@OneToOne** _bidirectional_:
 
           @Entity
           public class Library{
            
           @OneToOne(mappedBy = "address", cascade = CascadeType.ALL)
           private Address address;



           @Entity
           public class Address{

           @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
           @JoinColumn(name = "LIBRARY_FK", nullable = false)
           private Library library;
  
   
## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/e69d5129c06432fe0c6e879beffeb49a89c48672) : basic project:

  - Library, Address and Book @Entity _without_ basic CRUD operations (Read and Create)
  - without assigning `Library <n:m> Book` and `Library <1:1> Address`
  - H2 : library3 created
  - included **swagger**

- [version 2.0](https://github.com/AlbertProfe/cifojava2022-3/tree/ec3fcf283b14f925ff0037b754e9b0a995b49ca2) : test (JUnit, unitary test) basic project creating:
   1. tables (**DDL create and update**)
   2. objects and
   3. assign `Library <n:m> Book` _bidirectional_ by `LIBRARY_BOOK_JOIN_TABLE`
   4. **@ManyToMany** `Library <n:m> Book` _bidirectional_ by `LIBRARY_BOOK_JOIN_TABLE`

     ![@ManyToMany](https://drive.google.com/uc?id=1zCa95kflyRYEq5ClHocmDJkea7pEYvBT)

     ![Assign](https://drive.google.com/uc?id=19aZFT1odmht5MWdRVqyTxQFbm6OIXFM7)
 
- [version 3.0](https://github.com/AlbertProfe/cifojava2022-3/tree/8d09cd9d5b4381dba7052567f2449022751be711) : test (JUnit, unitary test)
  - Images and java class:

    [LibraryApplicationTests.java](https://github.com/AlbertProfe/cifojava2022-3/blob/8d09cd9d5b4381dba7052567f2449022751be711/library3/src/test/java/io/company/library/LibraryApplicationTests.java)

     ![Test OK](https://drive.google.com/uc?id=1mDT8xJqpH2ha0kGCHu9kJn8zqHV3N9vc)

     [LibraryApplicationTests: 5 total, 5 passed
](https://albertprofe.github.io/cifojava2022-images/)

     