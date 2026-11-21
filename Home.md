<html>
<body>
<!--StartFragment--><h1><span>Home — Servicios Backend de StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Versión:</span></strong><span> 0.3.0 — Hito 3</span><br><strong><span>Tecnologías:</span></strong><span> NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI</span><br><strong><span>Rama de referencia:</span></strong><span> </span><code><span>develop</span></code></p><div><hr></div><h2><span>1. Objetivo</span></h2><p><span>La página </span><strong><span>Home</span></strong><span> de StyleNow consume distintos servicios REST del Backend para presentar contenido dinámico, facilitar la navegación del catálogo y permitir que los usuarios accedan a las principales funcionalidades de la tienda.</span></p><p><span>Desde Home, los visitantes pueden:</span></p><ul><li><p><span>Explorar el catálogo de productos.</span></p></li><li><p><span>Consultar nuevas colecciones y ofertas.</span></p></li><li><p><span>Navegar por categorías destacadas.</span></p></li><li><p><span>Visualizar colecciones editoriales e inspiración.</span></p></li><li><p><span>Buscar productos.</span></p></li><li><p><span>Acceder al inicio de sesión y registro.</span></p></li><li><p><span>Consultar su carrito cuando están autenticados.</span></p></li><li><p><span>Abrir la ficha de un producto.</span></p></li></ul><p><span>La arquitectura reutiliza controladores de dominio existentes, sin implementar un controlador exclusivo para Home.</span></p><h2><span>2. Arquitectura Backend</span></h2><p><span>La aplicación utiliza una arquitectura modular organizada en controladores, servicios, contratos de repositorio y adaptadores de persistencia.</span></p><pre><code><span>Frontend React
      |
      | HTTP / JSON
      v
NestJS Controllers
      |
      v
Servicios de dominio
      |
      v
Puertos de repositorio
      |
      v
Adaptadores TypeORM
      |
      v
MySQL 8.4</span></code></pre><p><span>La versión 0.3.0 exige una conexión MySQL válida. No dispone de un mecanismo operativo de respaldo en memoria ni utiliza datos dummy cuando falla la conexión.</span></p><p><strong><span>Características:</span></strong></p><ul><li><p><span>API REST.</span></p></li><li><p><span>Validación mediante DTO y pipes.</span></p></li><li><p><span>Consultas de persistencia con TypeORM.</span></p></li><li><p><span>Autenticación JWT Bearer.</span></p></li><li><p><span>Control de acceso en recursos privados.</span></p></li><li><p><span>Documentación OpenAPI mediante Swagger.</span></p></li><li><p><span>Respuestas y errores HTTP estructurados.</span></p></li></ul><h2><span>3. Controladores utilizados</span></h2><p><span>La página Home y las acciones accesibles desde su navegación utilizan los siguientes controladores:</span></p>
Controller | Responsabilidad
-- | --
ProductosController | Catálogo, filtros, búsqueda y ficha de producto.
CategoriasController | Categorías del catálogo y categorías destacadas.
ColeccionesController | Colecciones editoriales e inspiración.
AuthController | Registro, inicio y cierre de sesión.
CarritoController | Consultar y modificar el carrito del usuario autenticado.

<p><span>Los filtros (</span><code><span>categoria</span></code><span>, </span><code><span>novedad</span></code><span>, </span><code><span>oferta</span></code><span>, </span><code><span>destacada</span></code><span>, etc.) no agregan operaciones HTTP independientes.</span></p><p><span>La autenticación y el carrito se documentan como funcionalidades complementarias accesibles desde el encabezado y la navegación.</span></p><h2><span>12. Flujo Backend de Home</span></h2><pre><code><span>HOME — FRONTEND REACT
│
├── Catálogo
│   ├── GET /productos
│   ├── GET /productos?novedad=true
│   └── GET /productos?oferta=true
│
├── Categorías populares
│   └── GET /categorias?destacada=true
│
├── Inspiración para ti
│   └── GET /colecciones
│
├── Búsqueda del header
│   └── GET /productos?search={texto}
│
├── Ficha de producto
│   └── GET /productos/:id
│
├── Autenticación
│   ├── POST /auth/registro
│   ├── POST /auth/login
│   └── POST /auth/logout
│
└── Carrito autenticado
    ├── GET    /usuarios/:usuarioId/carrito
    ├── POST   /usuarios/:usuarioId/carrito/items
    ├── PATCH  /usuarios/:usuarioId/carrito/items/:varianteId
    └── DELETE /usuarios/:usuarioId/carrito/items/:varianteId</span></code></pre><h2><span>13. Decisión de arquitectura</span></h2><p><span>No se implementa un </span><code><span>HomeController</span></code><span>.</span></p><p><span>Home es una composición de recursos de dominio independientes:</span></p><ul><li><p><span>Productos.</span></p></li><li><p><span>Categorías.</span></p></li><li><p><span>Colecciones.</span></p></li><li><p><span>Autenticación.</span></p></li><li><p><span>Carrito.</span></p></li></ul><p><span>Esta separación permite reutilizar los mismos servicios en otras pantallas y evita duplicar lógica de negocio.</span></p><p><strong><span>Persistencia:</span></strong><span> MySQL mediante TypeORM.</span></p><p><strong><span>Seguridad:</span></strong><span> recursos públicos separados de operaciones privadas protegidas por JWT y autorización.</span></p><p><strong><span>Documentación:</span></strong><span> Swagger/OpenAPI.</span></p><p><strong><span>Versión del código de referencia:</span></strong><span> StyleNow Backend 0.3.0.</span></p><h2><span>14. Consideraciones de despliegue e imágenes</span></h2><p><span>Las imágenes de las tarjetas de producto provienen del campo </span><code><span>imagenUrl</span></code><span> devuelto por la API.</span></p><p><span>La galería del detalle se entrega mediante el campo </span><code><span>imagenes</span></code><span>. Las imágenes cargadas por el módulo administrativo se sirven públicamente desde:</span></p><pre><code><span>GET /imagenes/productos/:archivo</span></code></pre><p><span>Las imágenes de categorías se referencian mediante </span><code><span>CategoriaResponseDto.imagenUrl</span></code><span>.</span></p><p><span>El Frontend debe utilizar el origen correspondiente a la API y resolver adecuadamente las URLs relativas.</span></p><p><strong><span>Nota:</span></strong><span> la versión de código 0.3.0 no implica por sí sola que un servidor remoto ejecute esa misma versión. La configuración de despliegue y el catálogo deben verificarse por entorno.</span></p><div><hr></div><h2><span>15. Referencias técnicas</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md"><span>README técnico</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md"><span>MER físico Hito 3</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md"><span>Documentación de entrega</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Home — Servicios Backend de StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Versión:** 0.3.0 — Hito 3  
**Tecnologías:** NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI  
**Rama de referencia:** `develop`

---

## 1. Objetivo

La página **Home** de StyleNow consume distintos servicios REST del Backend para presentar contenido dinámico, facilitar la navegación del catálogo y permitir que los usuarios accedan a las principales funcionalidades de la tienda.

Desde Home, los visitantes pueden:

- Explorar el catálogo de productos.
- Consultar nuevas colecciones y ofertas.
- Navegar por categorías destacadas.
- Visualizar colecciones editoriales e inspiración.
- Buscar productos.
- Acceder al inicio de sesión y registro.
- Consultar su carrito cuando están autenticados.
- Abrir la ficha de un producto.

La arquitectura reutiliza controladores de dominio existentes, sin implementar un controlador exclusivo para Home.

## 2. Arquitectura Backend

La aplicación utiliza una arquitectura modular organizada en controladores, servicios, contratos de repositorio y adaptadores de persistencia.

```text
Frontend React
      |
      | HTTP / JSON
      v
NestJS Controllers
      |
      v
Servicios de dominio
      |
      v
Puertos de repositorio
      |
      v
Adaptadores TypeORM
      |
      v
MySQL 8.4
```

La versión 0.3.0 exige una conexión MySQL válida. No dispone de un mecanismo operativo de respaldo en memoria ni utiliza datos dummy cuando falla la conexión.

**Características:**

- API REST.
- Validación mediante DTO y pipes.
- Consultas de persistencia con TypeORM.
- Autenticación JWT Bearer.
- Control de acceso en recursos privados.
- Documentación OpenAPI mediante Swagger.
- Respuestas y errores HTTP estructurados.

## 3. Controladores utilizados

La página Home y las acciones accesibles desde su navegación utilizan los siguientes controladores:

| Controller | Responsabilidad |
|---|---|
| `ProductosController` | Catálogo, filtros, búsqueda y ficha de producto. |
| `CategoriasController` | Categorías del catálogo y categorías destacadas. |
| `ColeccionesController` | Colecciones editoriales e inspiración. |
| `AuthController` | Registro, inicio y cierre de sesión. |
| `CarritoController` | Consultar y modificar el carrito del usuario autenticado. |

Los tres primeros controladores entregan el contenido público principal de Home.

## 4. Servicios HTTP principales

| Método | Endpoint | Controller | Función |
|---|---|---|---|
| GET | `/productos` | ProductosController | Consultar catálogo paginado. |
| GET | `/productos/:id` | ProductosController | Consultar ficha de producto. |
| GET | `/categorias` | CategoriasController | Consultar todas las categorías. |
| GET | `/categorias?destacada=true` | CategoriasController | Consultar categorías destacadas. |
| GET | `/colecciones` | ColeccionesController | Obtener colecciones editoriales. |

Todos estos endpoints son públicos y no requieren JWT.

Los filtros de consulta no se cuentan como endpoints independientes.

## 5. ProductosController

**Ruta base:** `/productos`

### 5.1. Obtener catálogo

```http
GET /productos
```

Devuelve productos paginados para las distintas secciones del sitio.

**DTO de entrada:** `FiltrarProductosDto`

**DTO de salida:** `ProductosPaginadosResponseDto`

Estructura de respuesta:

```json
{
  "productos": [
    {
      "id": 1,
      "nombre": "Vestido de lino",
      "precio": 29990,
      "imagenUrl": "https://cdn.stylenow.cl/productos/vestido-lino.jpg",
      "categoria": "mujer",
      "novedad": true,
      "oferta": false
    }
  ],
  "pagina": 1,
  "limite": 12,
  "total": 1
}
```

*Ejemplo ilustrativo de la estructura del contrato; no representa necesariamente los registros actuales de la base.*

### 5.2. Filtros disponibles

| Parámetro | Tipo | Descripción |
|---|---|---|
| `search` | string | Busca por nombre o descripción. |
| `categoria` | string | Filtra por slug de categoría. |
| `talla` | string | Filtra variantes disponibles por talla. |
| `color` | string | Filtra variantes disponibles por color. |
| `precioMin` | integer | Precio mínimo en CLP. |
| `precioMax` | integer | Precio máximo en CLP. |
| `novedad` | boolean | Filtra nueva colección. |
| `oferta` | boolean | Filtra productos en oferta. |
| `orden` | string | Criterio de ordenamiento. |
| `pagina` | integer | Página solicitada. |
| `limite` | integer | Cantidad de productos por página. |

Valores permitidos para `orden`:

- `relevancia`
- `precio_asc`
- `precio_desc`
- `nombre_asc`

La paginación comienza en la página 1. El límite predeterminado es 12 productos y el máximo permitido es 50.

### 5.3. Ejemplos de consultas

**Catálogo general:**

```http
GET /productos
```

**Productos para Mujer:**

```http
GET /productos?categoria=mujer
```

**Productos para Hombre:**

```http
GET /productos?categoria=hombre
```

**Accesorios:**

```http
GET /productos?categoria=accesorios
```

**Ofertas:**

```http
GET /productos?oferta=true
```

**Novedades:**

```http
GET /productos?novedad=true
```

**Búsqueda:**

```http
GET /productos?search=vestido
```

**Filtrado combinado:**

```http
GET /productos?categoria=mujer&precioMax=50000&orden=precio_asc
```

**Paginación:**

```http
GET /productos?pagina=2&limite=12
```

Los filtros se combinan mediante condiciones AND.

Una consulta sin coincidencias responde HTTP 200 con un arreglo `productos` vacío.

**Nota de compatibilidad:** el parámetro `genero` utilizado en documentación antigua no pertenece al contrato vigente. Para navegar por Mujer y Hombre se utilizan los slugs de categoría.

### 5.4. Obtener ficha de producto

```http
GET /productos/:id
```

Ejemplo:

```http
GET /productos/1
```

**Parámetro:** `id`, entero positivo.

**DTO de salida:** `ProductoDetalleResponseDto`

La ficha contiene información para mostrar:

- Nombre y descripción.
- Precio.
- Imagen principal y galería.
- Calificación.
- Colores y tallas.
- Guía de tallas.
- Variantes con disponibilidad de stock.

La consulta utiliza `IdPositivoPipe` y `ProductoExistentePipe`. Este último verifica la existencia del producto mediante el servicio conectado a MySQL.

**Respuestas:**

| HTTP | Resultado |
|---|---|
| 200 | Producto encontrado. |
| 400 | Identificador inválido. |
| 404 | Producto inexistente. |

## 6. CategoriasController

**Ruta base:** `/categorias`

### 6.1. Consultar categorías

```http
GET /categorias
```

**DTO de entrada:** `FiltrarCategoriasDto`

**DTO de salida:** `CategoriaResponseDto[]`

Cada categoría contiene:

- `id`
- `nombre`
- `slug`
- `imagenUrl`
- `destacada`

El campo `slug` se utiliza para filtrar productos:

```http
GET /productos?categoria={slug}
```

### 6.2. Categorías populares

```http
GET /categorias?destacada=true
```

Devuelve únicamente las categorías marcadas como destacadas.

Ejemplos de categorías del diseño:

- Mujer.
- Hombre.
- Accesorios.
- Calzado.

La sección Ofertas puede resolverse mediante:

```http
GET /productos?oferta=true
```

No necesita representar una categoría independiente.

Un valor distinto de `true` o `false` para `destacada` genera una respuesta HTTP 400.

## 7. ColeccionesController

**Ruta base:** `/colecciones`

### 7.1. Obtener colecciones editoriales

```http
GET /colecciones
```

**DTO de salida:** `ColeccionResponseDto[]`

Este endpoint alimenta la sección **Inspiración para ti**.

Cada colección editorial contiene:

- `id`
- `nombre`
- `descripcion`
- `imagenUrl`

Las colecciones editoriales son distintas de los looks de `/looks`, que agrupan productos y manejan información comercial.

El endpoint es público y de solo lectura.

## 8. Autenticación desde Home

El encabezado permite acceder al registro y al inicio de sesión.

### 8.1. Registro

```http
POST /auth/registro
```

**DTO de entrada:** `RegistrarUsuarioDto`

**DTO de salida:** `UsuarioResponseDto`

Crea un usuario, sus credenciales protegidas mediante hash y su carrito inicial.

Respuestas principales: 201, 400 y 409.

### 8.2. Inicio de sesión

```http
POST /auth/login
```

**DTO de entrada:** `LoginDto`

**DTO de salida:** `AuthResponseDto`

Devuelve un JWT de tipo Bearer y los datos públicos del usuario.

El cliente utiliza el token en solicitudes privadas:

```http
Authorization: Bearer {accessToken}
```

### 8.3. Cierre de sesión

```http
POST /auth/logout
```

Confirma el cierre de sesión del cliente.

**Limitación:** el logout no revoca el JWT en el servidor; la aplicación cliente debe descartar el token y este conserva su validez hasta su expiración.

## 9. Carrito de compras

El carrito pertenece al usuario autenticado.

**Ruta base:**

```text
/usuarios/:usuarioId/carrito
```

| Método | Endpoint | Función |
|---|---|---|
| GET | `/usuarios/:usuarioId/carrito` | Consultar carrito. |
| POST | `/usuarios/:usuarioId/carrito/items` | Agregar variante. |
| PATCH | `/usuarios/:usuarioId/carrito/items/:varianteId` | Actualizar cantidad. |
| DELETE | `/usuarios/:usuarioId/carrito/items/:varianteId` | Eliminar variante. |

DTO principales:

- `AgregarItemCarritoDto`
- `ActualizarCantidadDto`
- `CarritoResponseDto`

Las operaciones requieren JWT y autorización sobre el carrito del usuario.

Agregar productos al carrito no descuenta stock. El descuento ocurre cuando se confirma el pedido mediante el flujo transaccional de checkout.

## 10. DTO utilizados por Home

### Entrada

| DTO | Uso |
|---|---|
| `FiltrarProductosDto` | Consultas y filtros del catálogo. |
| `FiltrarCategoriasDto` | Categorías destacadas. |
| `RegistrarUsuarioDto` | Registro. |
| `LoginDto` | Inicio de sesión. |
| `AgregarItemCarritoDto` | Agregar variantes. |
| `ActualizarCantidadDto` | Modificar cantidades. |

### Salida

| DTO | Uso |
|---|---|
| `ProductosPaginadosResponseDto` | Listado con paginación. |
| `ProductoResponseDto` | Tarjeta de producto. |
| `ProductoDetalleResponseDto` | Ficha completa. |
| `CategoriaResponseDto` | Categorías. |
| `ColeccionResponseDto` | Colecciones editoriales. |
| `UsuarioResponseDto` | Datos públicos del usuario. |
| `AuthResponseDto` | Autenticación. |
| `CarritoResponseDto` | Carrito y totales. |
| `ErrorResponseDto` | Errores HTTP estructurados. |

## 11. Resumen de operaciones

### Contenido público principal de Home

| Controller | Operaciones |
|---|---:|
| ProductosController | 2 |
| CategoriasController | 1 |
| ColeccionesController | 1 |
| **Total** | **4** |

Los filtros (`categoria`, `novedad`, `oferta`, `destacada`, etc.) no agregan operaciones HTTP independientes.

La autenticación y el carrito se documentan como funcionalidades complementarias accesibles desde el encabezado y la navegación.

## 12. Flujo Backend de Home

```text
HOME — FRONTEND REACT
│
├── Catálogo
│   ├── GET /productos
│   ├── GET /productos?novedad=true
│   └── GET /productos?oferta=true
│
├── Categorías populares
│   └── GET /categorias?destacada=true
│
├── Inspiración para ti
│   └── GET /colecciones
│
├── Búsqueda del header
│   └── GET /productos?search={texto}
│
├── Ficha de producto
│   └── GET /productos/:id
│
├── Autenticación
│   ├── POST /auth/registro
│   ├── POST /auth/login
│   └── POST /auth/logout
│
└── Carrito autenticado
    ├── GET    /usuarios/:usuarioId/carrito
    ├── POST   /usuarios/:usuarioId/carrito/items
    ├── PATCH  /usuarios/:usuarioId/carrito/items/:varianteId
    └── DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

## 13. Decisión de arquitectura

No se implementa un `HomeController`.

Home es una composición de recursos de dominio independientes:

- Productos.
- Categorías.
- Colecciones.
- Autenticación.
- Carrito.

Esta separación permite reutilizar los mismos servicios en otras pantallas y evita duplicar lógica de negocio.

**Persistencia:** MySQL mediante TypeORM.

**Seguridad:** recursos públicos separados de operaciones privadas protegidas por JWT y autorización.

**Documentación:** Swagger/OpenAPI.

**Versión del código de referencia:** StyleNow Backend 0.3.0.

## 14. Consideraciones de despliegue e imágenes

Las imágenes de las tarjetas de producto provienen del campo `imagenUrl` devuelto por la API.

La galería del detalle se entrega mediante el campo `imagenes`. Las imágenes cargadas por el módulo administrativo se sirven públicamente desde:

```http
GET /imagenes/productos/:archivo
```

Las imágenes de categorías se referencian mediante `CategoriaResponseDto.imagenUrl`.

El Frontend debe utilizar el origen correspondiente a la API y resolver adecuadamente las URLs relativas.

**Nota:** la versión de código 0.3.0 no implica por sí sola que un servidor remoto ejecute esa misma versión. La configuración de despliegue y el catálogo deben verificarse por entorno.

---

## 15. Referencias técnicas

- [[Repositorio Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[README técnico](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
- [[MER físico Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)
- [[Documentación de entrega](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)