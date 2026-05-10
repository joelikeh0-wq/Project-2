# Task 2 - First REST API Spring Boot Application

A fully functional REST API built with Spring Boot, Spring Data JPA, and H2 Database. The application exposes CRUD endpoints for managing products, documented with Swagger UI.

---

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- H2 Database (in-memory)
- Swagger UI (OpenAPI)
- Maven

---

## Project Structure

```
src/
└── main/
    ├── java/
    │   └── pl/edu/vistula/firstrestapi/
    │       ├── product/
    │       │   ├── api/
    │       │   │   ├── request/
    │       │   │   │   ├── ProductRequest.java
    │       │   │   │   └── UpdateProductRequest.java
    │       │   │   ├── response/
    │       │   │   │   └── ProductResponse.java
    │       │   │   └── ProductController.java
    │       │   ├── domain/
    │       │   │   └── Product.java
    │       │   ├── repository/
    │       │   │   └── ProductRepository.java
    │       │   ├── service/
    │       │   │   └── ProductService.java
    │       │   └── support/
    │       │       ├── exception/
    │       │       │   └── ProductNotFoundException.java
    │       │       ├── ProductExceptionAdvisor.java
    │       │       ├── ProductExceptionSupplier.java
    │       │       └── ProductMapper.java
    │       ├── shared/
    │       │   └── api/
    │       │       └── response/
    │       │           └── ErrorMessageResponse.java
    │       └── FirstRestApiApplication.java
    └── resources/
        └── application.properties
```

---

## How to Run

1. Clone the repository
2. Open the project in IntelliJ IDEA
3. Let Maven download all dependencies
4. Run `FirstRestApiApplication.java`
5. The app will start on `http://localhost:8080`

---

## Database

The application uses an **H2 in-memory database**. Data is stored only while the application is running.

To access the H2 console:
1. Go to `http://localhost:8080/console`
2. Set JDBC URL to: `jdbc:h2:mem:testdb`
3. User Name: `sa`
4. Password: (leave empty)
5. Click Connect

---

## API Documentation (Swagger UI)

Swagger UI is available at:
`http://localhost:8080/swagger-ui/index.html`

Raw JSON API docs:
`http://localhost:8080/v3/api-docs`

### Swagger UI Screenshot
![Swagger UI](screenshots/swagger1.png)

![Swagger UI Expanded](screenshots/swagger2.png)

---

## Use Cases

### 1. POST `/api/v1/products` — Create a Product

Creates a new product and saves it to the database.

**Method:** POST  
**URL:** `http://localhost:8080/api/v1/products`  
**Request Body:**
```json
{
    "name": "First product"
}
```
**Response:** 201 Created
```json
{
    "id": 1,
    "name": "First product"
}
```

![Create a product](screenshots/Create%20a%20product.png)

---

### 2. GET `/api/v1/products/{id}` — Get Product by ID

Returns a single product by its ID.

**Method:** GET  
**URL:** `http://localhost:8080/api/v1/products/1`

**Response:** 200 OK
```json
{
    "id": 1,
    "name": "First product"
}
```

**If product not found:** 404 Not Found
```json
{
    "message": "Product with 99 not found"
}
```

![Get one product](screenshots/Get%20one%20product.png)

---

### 3. GET `/api/v1/products` — Get All Products

Returns a list of all products.

**Method:** GET  
**URL:** `http://localhost:8080/api/v1/products`

**Response:** 200 OK
```json
[
    {"id": 1, "name": "First product"},
    {"id": 2, "name": "Second product"},
    {"id": 3, "name": "Third product"}
]
```

![Get all products](screenshots/Get%20all%20products.png)

---

### 4. PUT `/api/v1/products/{id}` — Update a Product

Updates an existing product by its ID.

**Method:** PUT  
**URL:** `http://localhost:8080/api/v1/products/1`  
**Request Body:**
```json
{
    "name": "Updated product"
}
```
**Response:** 200 OK
```json
{
    "id": 1,
    "name": "Updated product"
}
```

![Update a product](screenshots/Update%20a%20product.png)

![Verify the update](screenshots/Verify%20the%20update.png)

---

### 5. DELETE `/api/v1/products/{id}` — Delete a Product

Deletes a product by its ID.

**Method:** DELETE  
**URL:** `http://localhost:8080/api/v1/products/2`

**Response:** 204 No Content

![Delete a product](screenshots/Delete%20a%20product.png)

![Verify deletion](screenshots/Verify%20deletion.png)

---

### 6. H2 Database Console

After creating products via the API, the data can be verified directly in the H2 console using:
```sql
SELECT * FROM PRODUCTS
```

![Database](screenshots/database.png)

---

## Key Annotations Explained

| Annotation | Description |
|------------|-------------|
| `@RestController` | Marks the class as a REST controller that handles HTTP requests and returns JSON |
| `@RequestMapping` | Sets the base URL path for all endpoints in the controller |
| `@PostMapping` | Handles HTTP POST requests |
| `@GetMapping` | Handles HTTP GET requests |
| `@PutMapping` | Handles HTTP PUT requests |
| `@DeleteMapping` | Handles HTTP DELETE requests |
| `@RequestBody` | Reads the JSON body of the request and maps it to a Java object |
| `@PathVariable` | Extracts a value from the URL path (e.g. `/products/{id}`) |
| `@Service` | Marks the class as a service containing business logic |
| `@Repository` | Marks the class as a repository responsible for database operations |
| `@Component` | Marks the class as a Spring-managed component |
| `@ControllerAdvice` | Handles exceptions globally across all controllers |
| `@ExceptionHandler` | Catches a specific exception and returns a proper HTTP response |
| `@Entity` | Marks the class as a JPA database entity |
| `@Id` | Marks the field as the primary key |
| `@GeneratedValue` | Auto-generates the primary key value |

---

## How It Works

1. The client sends an HTTP request to the `ProductController`
2. The controller passes the request to `ProductService` which contains the business logic
3. The service uses `ProductMapper` to convert between request/response objects and domain objects
4. The service calls `ProductRepository` (which extends `JpaRepository`) to read/write data
5. Hibernate translates the Java operations into SQL queries on the H2 database
6. The response is mapped back to a `ProductResponse` object and returned to the client
7. If a product is not found, `ProductNotFoundException` is thrown and caught by `ProductExceptionAdvisor`, returning a clean 404 error message
