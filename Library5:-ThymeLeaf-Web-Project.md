Welcome to the cifojava2022-3 wiki!

# Spring Boot Projects: Library5

## Base project

- Base project:
  - @Entity `book` and `List<Book>`
  - POM
  - ThymeLeaf dependency

- To work from base-project
  - DataBase H2: `Library2`
    -  [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that `UPDATE`) in `application.properties`
  - Application.properties
  - Command Line Runner with methods to test
  - @Service, @CrudRepository JPA 2.0, @Component
  - @Test JUnit Jupiter 

## New tools

  - ThymeLeaf `Templates Engine`
    - Most Thymeleaf **attributes allow their values to be set as or containing expressions**, which we will call Standard Expressions because of the dialects they are used in. These can be of five types:

           ${...} : Variable expressions.
           *{...} : Selection expressions.
           #{...} : Message (i18n) expressions.
           @{...} : Link (URL) expressions.
           ~{...} : Fragment expressions.

     - Attributes `th:`

           message: <p th:text="#{msg.welcome}">Welcome everyone!</p>
           list: <li th:each="book : ${books}" th:text="${book.title}">En las Orillas del Sar</li>
           link: <form th:action="@{/createOrder}">
           action: <input type="button" th:value**="#{form.submit}" />
           path: `<a th:href="@{/admin/users}">` 
      
     - How to write `th:`

        ![ThymeLeaf how TH: works (1/2)](https://drive.google.com/uc?id=1A6CldURgg_uUl7MV-0-vmHwxIlsx94VJ)



## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-3/tree/cbc8ee8d6302cca40b850bcaf7c45f1a9fd45a4d) : basic project from `library`

- [version 2.0](https://github.com/AlbertProfe/cifojava2022-3/tree/6b7e9b10f91ecfb434c24abca9a00b6c88b7afbf) : _evolving_ project with:
   - POM with [new](https://github.com/AlbertProfe/cifojava2022-3/blob/6b7e9b10f91ecfb434c24abca9a00b6c88b7afbf/library5/pom.xml) dependencies
   - H2-DB `library5` with:
     - application.properities
     - @Entity
     - @CrudRepository 
   - @Controller and @Service
   - new HTML: `newBook`   
   - some basic refactoring 
   - What exactly does Chrome render? And what does Thymeleaf do? 
     - Chrome dev inspector

        ![Chrome dev inspector](https://drive.google.com/uc?id=1ieF6e5gnDVTyVUAzlUtwBZrB3uxLA7-T)

     - ThymeLeaf Inspector Google Renderized 

        ![ThymeLeaf Inspector Google Renderized html](https://drive.google.com/uc?id=1rjEWoRUchDfAb5z1YO7ES0_SR_1fhOP9)

- [version 3.0](https://github.com/AlbertProfe/cifojava2022-3/tree/e9a13f1b5b41774afb8e0b259a939c11ff84ff80) : Commit #2 : v3.0 read, create and delete with THYMELEAF and W3.CSS


     - Create, Read and Update

         ![ThymeLeaf map flow (1/4)](https://drive.google.com/uc?id=1hy5liJHH9Bm6prp6XS6Y__bYXGrQ4_C2)

- [version 3.1](https://github.com/AlbertProfe/cifojava2022-3/tree/e051e245cb85d61b3856ef8eb5064ae09bbf6071/library5) : update (1/3)
- [version 3.2](https://github.com/AlbertProfe/cifojava2022-3/tree/73dfce762a81ca82938a2a27423930eb4817c113/library5) : update (2/3)
   - `th:href = "@{updateBook(bookIdFromView=${book.bookId})}" `
   -  `@RequestMapping("/updateBook")`
      `public String updateBook(@RequestParam("bookIdFromView") Long id, Model model) {}`

         ![ThymeLeaf map flow (2/4)](https://drive.google.com/uc?id=1StayhPWwlnsXFf2LIIghEu6EOhVw1e5z)

   -   `return "updateBook.html";`
   -  `<form action="#"`
        `th:action="@{replaceBook/{idFromView}(idFromView=${bookfromController.bookId})}"`
        `th:object="${bookfromController}" method="post">`

        
        
         ![ThymeLeaf map flow (3/4)](https://drive.google.com/uc?id=1ee2WD8t2M0virW9wkB7gn-lYhQgFz1ox)

- [version 3.3](https://github.com/AlbertProfe/cifojava2022-3/tree/5c8a6e470aff69db84ca29799a2aec73866983fe/library5) : update (3/3)
   -  `@PostMapping("/replaceBook/{idFromView}")`
       `public String replaceBook(@PathVariable("idFromView") Long id, Book book){`
            `//`
            `Optional<Book> bookFound = bookService.findBookById(id);`
            `if (bookFound.isPresent()) {`
                `bookService.createBook(book);`
                `return "redirect:/library/books";`
            `} else  return "notfound.html";`

         `}`

         ![ThymeLeaf map flow (4/4)](https://drive.google.com/uc?id=1-GbNUCR54BkGlxItiW0g5hLO1CDXFwsp)

    - Most Thymeleaf attributes allow their values to be set as or containing expressions, which we will call Standard Expressions because of the dialects they are used in. These can be of five types:

      - ${...} : Variable expressions.
      - *{...} : Selection expressions.
      - #{...} : Message (i18n) expressions.
      - @{...} : Link (URL) expressions.
      - ~{...} : Fragment expressions.


         ![ThymeLeaf how TH: works (2/2)](https://drive.google.com/uc?id=1SP5M245fitQk_i_H-4uqDFwj5nXx6ttx)
