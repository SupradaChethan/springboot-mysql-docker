# Spring Boot MySQL Product CRUD API

A simple RESTful API for managing products using Spring Boot and MySQL, containerized with Docker.

## Features

- Complete CRUD operations for products
- MySQL database integration
- Docker containerization
- RESTful API endpoints
- Input validation
- Search and filter capabilities

## Technologies

- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- MySQL 8.0
- Maven
- Docker & Docker Compose
- Lombok

## Prerequisites

- Docker and Docker Compose installed
- Java 17 (for local development)
- Maven 3.9+ (for local development)

## Quick Start with Docker

1. Clone the repository or navigate to the project directory

2. Start the application using Docker Compose:
```bash
docker-compose up -d
```

This will start both MySQL and the Spring Boot application.

3. The API will be available at `http://localhost:8080`

4. To stop the application:
```bash
docker-compose down
```

## Local Development Setup

1. Start MySQL locally or use Docker:
```bash
docker run -d \
  --name product-mysql \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=productdb \
  -p 3306:3306 \
  mysql:8.0
```

2. Build and run the application:
```bash
mvn clean install
mvn spring-boot:run
```

## API Endpoints

### Get all products
```bash
GET /api/products
```

### Get product by ID
```bash
GET /api/products/{id}
```

### Create a new product
```bash
POST /api/products
Content-Type: application/json

{
  "name": "Laptop",
  "description": "High-performance laptop",
  "price": 999.99,
  "quantity": 10
}
```

### Update a product
```bash
PUT /api/products/{id}
Content-Type: application/json

{
  "name": "Updated Laptop",
  "description": "Updated description",
  "price": 1099.99,
  "quantity": 15
}
```

### Delete a product
```bash
DELETE /api/products/{id}
```

### Search products by name
```bash
GET /api/products/search?name=laptop
```

### Get products in stock
```bash
GET /api/products/in-stock?minQuantity=5
```

## Example cURL Commands

### Create a product
```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laptop",
    "description": "High-performance laptop",
    "price": 999.99,
    "quantity": 10
  }'
```

### Get all products
```bash
curl http://localhost:8080/api/products
```

### Get product by ID
```bash
curl http://localhost:8080/api/products/1
```

### Update a product
```bash
curl -X PUT http://localhost:8080/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Laptop",
    "description": "Updated description",
    "price": 1099.99,
    "quantity": 15
  }'
```

### Delete a product
```bash
curl -X DELETE http://localhost:8080/api/products/1
```

### Search products
```bash
curl http://localhost:8080/api/products/search?name=laptop
```

## Database Schema

The `products` table structure:

| Column      | Type         | Description                |
|-------------|--------------|----------------------------|
| id          | BIGINT       | Primary key (auto-increment) |
| name        | VARCHAR(255) | Product name (required)    |
| description | VARCHAR(1000)| Product description        |
| price       | DECIMAL      | Product price (required)   |
| quantity    | INT          | Stock quantity (required)  |
| created_at  | DATETIME     | Creation timestamp         |
| updated_at  | DATETIME     | Last update timestamp      |

## Project Structure

```
springboot-mysql-docker/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/productapi/
│       │       ├── controller/
│       │       │   └── ProductController.java
│       │       ├── model/
│       │       │   └── Product.java
│       │       ├── repository/
│       │       │   └── ProductRepository.java
│       │       ├── service/
│       │       │   └── ProductService.java
│       │       └── ProductApiApplication.java
│       └── resources/
│           └── application.properties
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## Configuration

Database configuration can be modified in:
- `src/main/resources/application.properties` (for local development)
- `docker-compose.yml` (for Docker deployment)

## Troubleshooting

### Port already in use
If port 8080 or 3306 is already in use, modify the ports in `docker-compose.yml`:
```yaml
ports:
  - "8081:8080"  # Change host port
```

### Database connection issues
Ensure MySQL is running and the credentials in `application.properties` match your database configuration.

### View logs
```bash
docker-compose logs -f app
docker-compose logs -f mysql
```

## License

This project is open source and available for educational purposes.
