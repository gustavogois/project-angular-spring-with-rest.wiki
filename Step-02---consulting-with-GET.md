# Consulting first resource with GET

- Create:
    - Model (```model```)
    - Repository (```repository```) - consists of a interface that extends ```JpaRepository```, a JPA's Interface that offers many useful services to data access (Spring JPA)
    - Controller (```resource```) - Categoria's resource
        - ```@RestController``` - indicates that it is a REST controller, providing several facilities in the return of the methods
        - ```@RequestMapping("/categoria")``` - maps the request 
        - ```@GetMapping``` - maps the HTTP Method for this request 

# Testing (Postman)
- localhost:8080/categorias with GET