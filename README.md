# RepProductos: API REST de productos

API REST para crear, consultar y actualizar productos de un catálogo. Está hecha con **Java y Spring Boot**, guarda los datos en **PostgreSQL** y crea las tablas con migraciones de **Flyway**.

## Tecnologías

- Java 25
- Spring Boot 4 (Web MVC y Spring Data JPA)
- PostgreSQL
- Flyway, para las migraciones de base de datos
- Lombok
- Maven

## Endpoints

La API corre en el puerto `8082`.

| Método | Ruta | Qué hace | Respuesta |
| --- | --- | --- | --- |
| `GET` | `/products/{id}` | Consulta un producto por su id | `200 OK` con el producto |
| `POST` | `/products` | Crea un producto | `201 Created` |
| `PUT` | `/products/{id}` | Actualiza un producto | `204 No Content` |

Ejemplo del cuerpo para `POST` y `PUT`:

```json
{
  "sellerId": 1,
  "brandId": 1,
  "name": "Teclado mecánico",
  "description": "Teclado con switches rojos",
  "price": 189900.00,
  "stock": 25
}
```

## Base de datos

La migración `V1__dbProduct.sql` crea cuatro tablas:

- `products`: nombre, descripción, precio, stock, estado y fechas.
- `brands`: marcas de los productos.
- `categories`: categorías.
- `product_categories`: relación muchos a muchos entre productos y categorías.

El precio y el stock no pueden ser negativos, y al borrar una marca sus productos quedan sin marca.

## Cómo correrlo

1. Ten Java 25 y una base de datos PostgreSQL vacía.
2. Define estas variables de entorno:

   ```bash
   DATASOURCE_URL=jdbc:postgresql://localhost:5432/productos
   DATASOURCE_USERNAME=tu_usuario
   DATASOURCE_PASSWORD=tu_contraseña
   ```

3. Arranca la aplicación:

   ```bash
   ./mvnw spring-boot:run
   ```

   Flyway crea las tablas la primera vez que arranca.

## Estructura

```
src/main/java/com/example/demo
├── controller   # Endpoints REST
├── dto          # Objetos de entrada (request) y salida (response)
├── entity       # Entidades JPA
├── exception    # Excepciones propias
├── repository   # Acceso a datos con Spring Data JPA
└── service      # Lógica de negocio (interfaz e implementación)
```

## Próximos pasos

- Listar y eliminar productos (`GET /products` y `DELETE /products/{id}`).
- Validar los datos de entrada con Bean Validation.
- Devolver `404 Not Found` cuando el producto no existe.
- Agregar pruebas unitarias del servicio.
