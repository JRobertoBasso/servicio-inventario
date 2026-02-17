# Servicio Inventario

Microservicio REST para gestión de inventario desarrollado con Spring Boot.

## Requisitos
- Java 17+
- Maven
- Docker

## Ejecutar Localmente

mvn spring-boot:run

## Construir JAR

mvn clean package

## Construir Imagen Docker

docker build -t servicio-inventario .

## Ejecutar Contenedor

docker run -p 8080:8080 servicio-inventario

## Endpoints

GET /api/products
POST /api/products
GET /api/products/{id}
PUT /api/products/{id}
DELETE /api/products/{id}