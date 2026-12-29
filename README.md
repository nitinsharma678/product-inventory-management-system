# Product Inventory Management System (Spring Boot)

A RESTful inventory backend service built with **Spring Boot**, **Spring Data JPA (Hibernate)**, **Maven**, and **MySQL** for tracking product catalogs, categories, pricing, and stock levels.

## Tech Stack
- **Java 17+**
- **Spring Boot 3.3.5** (Spring Web, Spring Data JPA)
- **Hibernate ORM**
- **MySQL**
- **Maven** (VS Code / Command Prompt)

## Project Structure
```text
src/main/java/com/nitin/inventory/
├── ProductInventoryApplication.java
├── controller/ProductController.java
├── model/Product.java
├── repository/ProductRepository.java
└── service/ProductService.java
```

## Setup & Run
1. Create the database in MySQL Workbench:
   ```sql
   CREATE DATABASE IF NOT EXISTS product_inventory;
   ```
2. Run the application from Command Prompt:
   ```cmd
   set DB_PASSWORD=your_mysql_password
   mvn spring-boot:run
   ```

## REST API Endpoints
- `GET /api/products` — List all products
- `GET /api/products/{id}` — Get product by ID
- `GET /api/products/category/{category}` — Filter products by category
- `GET /api/products/low-stock?threshold=10` — Get products below stock threshold
- `POST /api/products` — Add a new product
- `PUT /api/products/{id}` — Update product details or stock
- `DELETE /api/products/{id}` — Delete a product

### Sample `POST /api/products` Body
```json
{
  "name": "Wireless Mouse",
  "sku": "WM-1001",
  "category": "Electronics",
  "price": 799.0,
  "quantity": 25
}
```
