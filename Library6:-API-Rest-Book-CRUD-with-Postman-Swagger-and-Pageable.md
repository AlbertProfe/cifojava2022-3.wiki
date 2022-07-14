Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects: Library6

## Base project

- Base project:
  - @Entity `book` and `List<Book>`
  - POM
  - @RestController

- To work from base-project
  - DataBase H2: `Library2`
    -  [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that `UPDATE`) in `application.properties`
  - Application.properties
  - Command Line Runner with methods to test (`Java Faker`)
  - @CrudRepository JPA 2.0, @Component
  - @Test JUnit Jupiter 

## New tools

  - Seurity:
    - `Inject` from `@Value{$(password)}` into java class, DynamoDB example: [linlk](https://github.com/AlbertProfe/cifojava2022-5/tree/7934e2e8e9de9250c17cbb38d5911e37e8ce5eca/library12)
    - [Vault](https://spring.io/guides/gs/vault-config/) is a secrets management system allowing you to store sensitive data which is encrypted at rest. It’s ideal to store sensitive configuration details such as passwords, encryption keys, API keys.
    - Encryption with `java BCrypt`: [link](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/crypto/bcrypt/BCrypt.html), [project](https://github.com/AlbertProfe/cifojava2022-5/wiki/Library11-:-Web-Spring-Boot-Project-Thyemleaf-Security-Password-BCrypt)
    - Environment variables Heroku: [link](https://devcenter.heroku.com/articles/config-vars)
  - `Interface PagingAndSortingRepository<T,ID>`: [class](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/PagingAndSortingRepository.html)
    -  [CrudRepository](http://static.springsource.org/spring-data/data-commons/docs/current/api/org/springframework/data/repository/CrudRepository.html) mainly provides CRUD functions, if any doubt, **use this @Repository**
    - [PagingAndSortingRepository](http://static.springsource.org/spring-data/data-commons/docs/current/api/org/springframework/data/repository/PagingAndSortingRepository.html) provides methods to do **pagination and sorting records** (extends CrudRepository).
    - [JpaRepository](http://static.springsource.org/spring-data/data-jpa/docs/current/api/org/springframework/data/jpa/repository/JpaRepository.html) provides some JPA-related methods such as _flushing the persistence context_ and deleting records in a **batch**.

           @Repository
           //public interface BookRepository extends CrudRepository <Book, Long> {
           public interface BookRepository extends PagingAndSortingRepository<Book, Long> {
           }


           //CRUD: read
           @GetMapping("books")
           public Page bookPageable(Pageable pageable) {
           return bookRepository.findAll(pageable);
           }          
    
     
        ![Crud vs PagingAndSorting](https://1.bp.blogspot.com/-3fmc40FtehA/XRhPm1VUEpI/AAAAAAAAGKQ/tj082RmNX0k0WpUo9gKToN7tKr5i4uJigCLcBGAs/s1600/spring-data-jpa-diagram.png)

- css to paginate: [w3 css pagination](https://www.w3schools.com/css/css3_pagination.asp#)
- test th: [Thymeleaf Testing Library](https://github.com/thymeleaf/thymeleaf-testing)

## Versions
 
- [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/90d819e54ebbd95d85243ef74040638798bb1b62/library6) : basic project from `library1` with `Pageable`

   - `http://localhost:8080/api/books?size=2`
      pagination [page=0, size=2] 
   - `/api/books`
     sort by [id, descending] (default) & pagination [page=0, size=20] **(default)**
   - `/api/books?sort=title,asc`
     sort by [title, ascending] & pagination [page=0, size=20] **(default)**
   - `/api/books?sort=author,desc&sort=title,asc`
     order by column [author, descending], then order by column [title, ascending] & pagination [page=0, size=20] **(default)**
   - `/api/books?page=1&size=5&sort=author,desc&sort=title,asc`
      order by column [author, descending], then order by column [title, ascending] & pagination [page=1, size=5] 
    
    [Images PagingAndSorting](https://drive.google.com/drive/folders/1uARI3Vdla5H6Iqe5J65u0Xi8XxNUz02Z?usp=sharing)

 
- [version 2.0](https://github.com/AlbertProfe/cifojava2022-3/tree/4feab444fc12588e3d81bc2c7957e62a220eeec2/library6) : basic project from `library1` with `Pageable` and Thymeleaf, @Service and @Controller for TH html :

   - @Service `findPaginated(int pageNo, int pageSize)`

          public Page<Book> findPaginated(int pageNo, int pageSize) {
             Pageable pageable = PageRequest.of(pageNo - 1, pageSize);
             return bookRepository.findAll(pageable);
          }

   - @Controller  `booksPaginated(@PathVariable(value = "pageNo")`

         @GetMapping("/page/{pageNo}")
         public String booksPaginated(@PathVariable(value = "pageNo") int pageNo, Model model) {

           int pageSize = 10;

           Page<Book> page = bookService.findPaginated(pageNo, pageSize);
           List<Book> listBooks = page.getContent();

           model.addAttribute("currentPage", pageNo);
           model.addAttribute("totalPages", page.getTotalPages());
           model.addAttribute("totalItems", page.getTotalElements());
           model.addAttribute("listBooks", listBooks);

           return "books";
        }



![Pagination HTML TH](https://drive.google.com/uc?id=1pF2yR2U6ilfQ5WYqEG0faNfIS5JXt_EM)


- [version 2.1 and 2.2](https://github.com/AlbertProfe/cifojava2022-3/tree/0b15d01c098821f07cf4c8f7a10828ef5080bdb7/library6) : minor changes in TH: **and security**

           <div th:if="${totalPages > 1}">

            <!-- qty total books -->
            <div>
                Total Rows: [[${totalItems}]]
            </div>

            <!-- render all LINKS TO Controller -->
            <!-- we wil not render the LINK of the page we are -->
            <div>
                <span th:each="i: ${#numbers.sequence(1, totalPages)}">
                <a th:if="${currentPage != i}" th:href="@{'/page/' + ${i}}">[[${i}]]</a>
                <span th:unless="${currentPage != i}">[[${i}]]</span>&nbsp;
                </span>
            </div>

           <!-- link to PREVIOUS PAGE -->
           <div>
                <a th:if="${currentPage < totalPages}" th:href="@{'/page/' + ${currentPage - 1}}">Previous</a>
                <span th:unless="${currentPage < totalPages}">Previous</span>
           </div>

           <!-- link to NEXT PAGE -->
            <div>
                <a th:if="${currentPage < totalPages}" th:href="@{'/page/' + ${currentPage + 1}}">Next</a>
                <span th:unless="${currentPage < totalPages}">Next</span>
            </div>

            <!-- link to LAST PAGE -->
            <div>
                <a th:if="${currentPage < totalPages}" th:href="@{'/page/' + ${totalPages}}">Last</a>
                <span th:unless="${currentPage < totalPages}">Last</span>
            </div>

            <!-- link to FIRST PAGE -->
            <div>
                <a th:href="@{'/page/' + 1}">First Page</a>
            </div>
            </div>

   - [application.properties](https://github.com/AlbertProfe/cifojava2022-3/blob/0b15d01c098821f07cf4c8f7a10828ef5080bdb7/library6/src/main/resources/application.properties) 
   - Heroku **Config Vars**, [Configuration and Config Vars](https://devcenter.heroku.com/articles/config-vars) : a **single app always runs in [multiple environments](https://devcenter.heroku.com/articles/multiple-environments), including at least on your development machine** and in production on Heroku. An open-source app might be deployed to hundreds of different environments.

        ![heorku](https://drive.google.com/uc?id=17jhSU9RJGhrv1ahFOAAT6Bh703DETOXp)
