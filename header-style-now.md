# Header — Servicios Backend

## 1. Objetivo

El **Header** es un componente global reutilizado por las diferentes páginas de StyleNow.

Permite al usuario acceder a las principales funcionalidades de navegación de la aplicación.

---

## 2. Funcionalidades

El Header contempla:

```text
Header
│
├── Logo
├── Menú
├── Buscador
├── Sign Up
├── Sign In
├── Sesión del usuario
├── Carrito
└── Navegación
    ├── Looks
    ├── Comunidad
    └── Ayuda
```

No todas las acciones requieren servicios Backend.

Por ejemplo:

```text
Logo
Menú visual
Links de navegación
```

pueden resolverse mediante navegación Frontend.

---

# 3. Controllers utilizados

```text
ProductosController
AuthController
CarritoController
```

---

# 4. Servicios HTTP

| Método | Endpoint | Controller | Función |
|---|---|---|---|
| GET | `/productos?search=` | `ProductosController` | Buscar productos |
| POST | `/auth/registro` | `AuthController` | Registrar usuario |
| POST | `/auth/login` | `AuthController` | Iniciar sesión |
| GET | `/auth/me` | `AuthController` | Obtener usuario autenticado |
| POST | `/auth/logout` | `AuthController` | Cerrar sesión |
| GET | `/usuarios/:usuarioId/carrito` | `CarritoController` | Obtener estado/resumen del carrito |

---

# 5. ProductosController — Buscador

Ruta base:

```http
/productos
```

## Buscar productos

```http
GET /productos?search=vestido
```

Ejemplos:

```http
GET /productos?search=vestido
GET /productos?search=chaqueta
GET /productos?search=zapatillas
```

### DTO de entrada

```text
FiltrarProductosDto
```

### DTO de salida

```text
ProductoResponseDto[]
```

El mismo endpoint de productos puede reutilizarse para búsqueda y catálogo.

No es necesario crear:

```text
BusquedaController
```

---

# 6. AuthController

Ruta base:

```http
/auth
```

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

### Código esperado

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

### Código esperado

```text
200 OK
```

---

## Consultar sesión

```http
GET /auth/me
```

Permite determinar si existe un usuario autenticado y adaptar el Header.

Por ejemplo:

```text
Usuario no autenticado:

Sign Up
Sign In

Usuario autenticado:

Mi cuenta
Cerrar sesión
```

### DTO de salida

```text
UsuarioResponseDto
```

---

## Cerrar sesión

```http
POST /auth/logout
```

Permite finalizar la sesión actual.

### Código esperado

```text
200 OK
```

---

# 7. CarritoController

El Header muestra acceso al carrito de compras.

```http
GET /usuarios/:usuarioId/carrito
```

Permite obtener información como:

```text
cantidadItems
subtotal
```

La administración completa del carrito se documenta en:

```text
Carrito de Compras — Servicios Backend
```

---

# 8. Navegación global

Los siguientes elementos no requieren necesariamente una llamada Backend al hacer clic:

```text
Logo
Looks
Comunidad
Ayuda
Menú
```

El Router del Frontend puede encargarse de navegar hacia las páginas correspondientes.

---

# 9. DTOs utilizados

## DTOs de entrada

```text
FiltrarProductosDto
RegistrarUsuarioDto
LoginDto
```

## DTOs de salida

```text
ProductoResponseDto
UsuarioResponseDto
AuthResponseDto
CarritoResponseDto
```

---

# 10. Resumen

```text
ProductosController → 1 operación HTTP
AuthController      → 4 operaciones HTTP
CarritoController   → 1 operación HTTP
```

Total:

```text
6 operaciones HTTP principales
```

---

# 11. Flujo Backend

```text
HEADER
│
├── Buscador
│   └── GET /productos?search=
│
├── Sign Up
│   └── POST /auth/registro
│
├── Sign In
│   └── POST /auth/login
│
├── Sesión
│   ├── GET /auth/me
│   └── POST /auth/logout
│
└── Carrito
    └── GET /usuarios/:usuarioId/carrito
```