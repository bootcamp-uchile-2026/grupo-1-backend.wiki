# Home — Servicios Backend

## 1. Objetivo

La página Home de StyleNow consume distintos servicios Backend para mostrar contenido dinámico y permitir acciones principales del usuario.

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

# 7. DTOs utilizados por Home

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

# 8. Resumen por Controller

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
---

# 11. Resumen de servicios de Home

```text
ProductosController     → 2 operaciones HTTP
CategoriasController    → 1 operación HTTP
ColeccionesController   → 1 operación HTTP
```

Total:

```text
4 operaciones HTTP principales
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
       └── GET /colecciones
 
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
```