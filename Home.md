# Home — Servicios Backend

## 1. Objetivo

La página Home de StyleNow consume distintos servicios Backend para mostrar contenido dinámico y permitir acciones principales del usuario.

La Home no necesita un `HomeController`.

Se reutilizan Controllers existentes según el recurso correspondiente.

---

## 2. Controllers utilizados

La Home utiliza los siguientes Controllers:

```text
ProductosController
CategoriasController
ColeccionesController
AuthController
CarritoController
```

---

## 3. Servicios HTTP de Home

| Método | Endpoint | Controller | Función |
|---|---|---|---|
| GET | `/productos` | `ProductosController` | Consultar productos |
| GET | `/productos/:id` | `ProductosController` | Abrir ficha de producto |
| GET | `/categorias` | `CategoriasController` | Obtener categorías |
| GET | `/categorias?destacada=true` | `CategoriasController` | Obtener categorías populares |
| GET | `/colecciones` | `ColeccionesController` | Obtener contenido de inspiración / Looks |
| POST | `/auth/registro` | `AuthController` | Registrar usuario |
| POST | `/auth/login` | `AuthController` | Iniciar sesión |
| GET | `/usuarios/:usuarioId/carrito` | `CarritoController` | Consultar carrito |
| POST | `/usuarios/:usuarioId/carrito/items` | `CarritoController` | Agregar producto al carrito |
| PATCH | `/usuarios/:usuarioId/carrito/items/:varianteId` | `CarritoController` | Modificar cantidad |
| DELETE | `/usuarios/:usuarioId/carrito/items/:varianteId` | `CarritoController` | Eliminar producto del carrito |

---

# 4. ProductosController

Ruta base:

```http
/productos
```

## Obtener productos

```http
GET /productos
```

Permite obtener productos para la navegación y las distintas secciones relacionadas con catálogo.

Puede utilizar filtros mediante Query Parameters.

Ejemplos:

```http
GET /productos?genero=mujer
GET /productos?genero=hombre
GET /productos?categoria=accesorios
GET /productos?oferta=true
GET /productos?novedad=true
```

### DTO utilizado

```text
FiltrarProductosDto
```

### Respuesta

```text
ProductoResponseDto[]
```

---

## Abrir ficha de producto

Cuando el usuario selecciona un producto:

```http
GET /productos/:id
```

Ejemplo:

```http
GET /productos/12
```

### Path Parameter

```text
id
```

### Respuesta

```text
ProductoDetalleResponseDto
```

---

# 5. CategoriasController

Ruta base:

```http
/categorias
```

## Obtener categorías

```http
GET /categorias
```

Permite obtener las categorías disponibles del catálogo.

### Respuesta

```text
CategoriaResponseDto[]
```

---

## Categorías populares

La sección:

```text
Categorías populares
```

puede utilizar:

```http
GET /categorias?destacada=true
```

Esto permite obtener únicamente las categorías destacadas para Home.

Ejemplos visuales:

```text
Mujer
Hombre
Accesorios
Ofertas
```

---

# 6. ColeccionesController

Ruta base:

```http
/colecciones
```

## Obtener colecciones

La sección:

```text
Inspiración para ti
```

utiliza:

```http
GET /colecciones
```

### Respuesta

```text
ColeccionResponseDto[]
```

Este servicio permite obtener las imágenes o colecciones mostradas en la sección de inspiración.

---

# 7. AuthController

Ruta base:

```http
/auth
```

El Header de Home permite:

```text
Sign Up
Sign In
```

---

## Registro

```http
POST /auth/registro
```

### DTO de entrada

```text
RegistrarUsuarioDto
```

### DTO de salida

```text
UsuarioResponseDto
```

### Código HTTP esperado

```text
201 Created
```

---

## Inicio de sesión

```http
POST /auth/login
```

### DTO de entrada

```text
LoginDto
```

### DTO de salida

```text
AuthResponseDto
```

### Código HTTP esperado

```text
200 OK
```

---

# 8. CarritoController

Ruta base:

```http
/usuarios/:usuarioId/carrito
```

El icono del carrito del Header permite acceder al carrito del usuario.

---

## Consultar carrito

```http
GET /usuarios/:usuarioId/carrito
```

### Path Parameter

```text
usuarioId
```

### Respuesta

```text
CarritoResponseDto
```

---

## Agregar producto

```http
POST /usuarios/:usuarioId/carrito/items
```

### Path Parameter

```text
usuarioId
```

### DTO de entrada

```text
AgregarItemCarritoDto
```

### DTO de salida

```text
CarritoResponseDto
```

---

## Modificar cantidad

```http
PATCH /usuarios/:usuarioId/carrito/items/:varianteId
```

### Path Parameters

```text
usuarioId
varianteId
```

### DTO de entrada

```text
ActualizarCantidadDto
```

### DTO de salida

```text
CarritoResponseDto
```

---

## Eliminar producto

```http
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

### Path Parameters

```text
usuarioId
varianteId
```

### DTO de salida

```text
CarritoResponseDto
```

El contrato actual utiliza:

```text
200 OK
```

porque después de eliminar la línea puede devolverse el carrito actualizado.

---

# 9. DTOs utilizados por Home

## DTOs de entrada

```text
FiltrarProductosDto
RegistrarUsuarioDto
LoginDto
AgregarItemCarritoDto
ActualizarCantidadDto
```

## DTOs de salida

```text
ProductoResponseDto
ProductoDetalleResponseDto
CategoriaResponseDto
ColeccionResponseDto
UsuarioResponseDto
AuthResponseDto
CarritoResponseDto
ItemCarritoResponseDto
```

---

# 10. Resumen por Controller

## ProductosController

```text
GET /productos
GET /productos/:id
```

## CategoriasController

```text
GET /categorias
```

Query opcional:

```text
destacada
```

## ColeccionesController

```text
GET /colecciones
```

## AuthController

```text
POST /auth/registro
POST /auth/login
```

## CarritoController

```text
GET    /usuarios/:usuarioId/carrito
POST   /usuarios/:usuarioId/carrito/items
PATCH  /usuarios/:usuarioId/carrito/items/:varianteId
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

---

# 11. Resumen de servicios de Home

```text
ProductosController     → 2 operaciones HTTP
CategoriasController    → 1 operación HTTP
ColeccionesController   → 1 operación HTTP
AuthController          → 2 operaciones HTTP
CarritoController       → 4 operaciones HTTP
```

Total:

```text
10 operaciones HTTP principales
```

> Las variantes como `?destacada=true`, `?genero=mujer`, `?oferta=true` o `?novedad=true` son Query Parameters del mismo endpoint y no se cuentan como métodos HTTP adicionales.

---

# 12. Flujo Backend de Home

```text
HOME
 │
 ├── Productos
 │     ├── GET /productos
 │     └── GET /productos/:id
 │
 ├── Categorías
 │     └── GET /categorias
 │
 ├── Inspiración
 │     └── GET /colecciones
 │
 ├── Sign Up
 │     └── POST /auth/registro
 │
 ├── Sign In
 │     └── POST /auth/login
 │
 └── Carrito
       ├── GET
       ├── POST
       ├── PATCH
       └── DELETE
```

---

# 13. Decisión de arquitectura

No se crea:

```text
HomeController
```


La pantalla consume distintos recursos existentes:

```text
Productos
Categorías
Colecciones
Auth
Carrito
```