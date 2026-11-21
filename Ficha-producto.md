<html>
<body>
<!--StartFragment--><h1><span>Ficha de Producto — Servicios Backend StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Versión:</span></strong><span> 0.3.0 — Hito 3</span><br><strong><span>Tecnologías:</span></strong><span> NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI</span><br><strong><span>Estado:</span></strong><span> Consulta de productos, variantes, carrito y favoritos implementada.</span></p><div><hr></div><h2><span>1. Objetivo</span></h2><p><span>La </span><strong><span>Ficha de Producto</span></strong><span>, también denominada </span><strong><span>Product Detail Page (PDP)</span></strong><span>, permite consultar información detallada de un producto y ejecutar las principales acciones asociadas a la compra.</span></p><p><span>Desde esta pantalla, el usuario puede:</span></p><ul><li><p><span>Consultar el nombre y precio del producto.</span></p></li><li><p><span>Visualizar su imagen principal y galería.</span></p></li><li><p><span>Revisar la descripción.</span></p></li><li><p><span>Consultar su calificación.</span></p></li><li><p><span>Identificar si corresponde a una novedad u oferta.</span></p></li><li><p><span>Seleccionar color y talla.</span></p></li><li><p><span>Consultar la disponibilidad por variante.</span></p></li><li><p><span>Acceder a la guía de tallas.</span></p></li><li><p><span>Agregar una variante al carrito.</span></p></li><li><p><span>Guardar el producto en favoritos.</span></p></li><li><p><span>Consultar información comercial complementaria.</span></p></li></ul><p><span>La consulta del producto es pública. Las operaciones sobre el carrito y los favoritos requieren autenticación.</span></p><h2><span>2. Arquitectura Backend</span></h2><p><span>La PDP es una pantalla del Frontend que utiliza distintos recursos de negocio.</span></p><p><span>No existe ni se necesita un </span><code><span>PdpController</span></code><span>.</span></p><pre><code><span>Frontend React — PDP
        |
        ├── ProductosController
        |       └── GET /productos/:id
        |
        ├── CarritoController
        |       └── POST /usuarios/:usuarioId/carrito/items
        |
        └── FavoritosController
                └── POST /usuarios/:usuarioId/favoritos
                        |
                        v
                Servicios de dominio
                        |
                        v
                Repositorios TypeORM
                        |
                        v
                    MySQL 8.4</span></code></pre><h3><span>Responsabilidades</span></h3>
Componente | Función
-- | --
ProductosController | Consultar la información del producto.
ProductosService | Recuperar el detalle desde la persistencia.
CarritoController | Agregar variantes al carrito.
CarritoService | Validar cantidades y stock.
FavoritosController | Guardar productos favoritos.
FavoritosService | Validar y registrar favoritos.

<h2><span>19. Referencias técnicas</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio StyleNow Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/productos.controller.ts"><span>ProductosController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/producto-detalle-response.dto.ts"><span>ProductoDetalleResponseDto</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/variante-response.dto.ts"><span>VarianteResponseDto</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts"><span>CarritoController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/favoritos.controller.ts"><span>FavoritosController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/p5-imagenes-productos.md"><span>Documentación de imágenes</span></a></p></li></ul><div><hr></div><p><strong><span>Desarrollado por Grupo 1 — StyleNow</span></strong></p><p><strong><span>Estado Hito 3:</span></strong><span> ficha de producto pública integrada con catálogo, variantes, galería, carrito y favoritos, utilizando persistencia MySQL y autenticación JWT para operaciones privadas.</span></p><!--EndFragment-->
</body>
</html># Ficha de Producto — Servicios Backend StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Versión:** 0.3.0 — Hito 3  
**Tecnologías:** NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI  
**Estado:** Consulta de productos, variantes, carrito y favoritos implementada.

---

## 1. Objetivo

La **Ficha de Producto**, también denominada **Product Detail Page (PDP)**, permite consultar información detallada de un producto y ejecutar las principales acciones asociadas a la compra.

Desde esta pantalla, el usuario puede:

- Consultar el nombre y precio del producto.
- Visualizar su imagen principal y galería.
- Revisar la descripción.
- Consultar su calificación.
- Identificar si corresponde a una novedad u oferta.
- Seleccionar color y talla.
- Consultar la disponibilidad por variante.
- Acceder a la guía de tallas.
- Agregar una variante al carrito.
- Guardar el producto en favoritos.
- Consultar información comercial complementaria.

La consulta del producto es pública. Las operaciones sobre el carrito y los favoritos requieren autenticación.

## 2. Arquitectura Backend

La PDP es una pantalla del Frontend que utiliza distintos recursos de negocio.

No existe ni se necesita un `PdpController`.

```text
Frontend React — PDP
        |
        ├── ProductosController
        |       └── GET /productos/:id
        |
        ├── CarritoController
        |       └── POST /usuarios/:usuarioId/carrito/items
        |
        └── FavoritosController
                └── POST /usuarios/:usuarioId/favoritos
                        |
                        v
                Servicios de dominio
                        |
                        v
                Repositorios TypeORM
                        |
                        v
                    MySQL 8.4
```

### Responsabilidades

| Componente | Función |
|---|---|
| `ProductosController` | Consultar la información del producto. |
| `ProductosService` | Recuperar el detalle desde la persistencia. |
| `CarritoController` | Agregar variantes al carrito. |
| `CarritoService` | Validar cantidades y stock. |
| `FavoritosController` | Guardar productos favoritos. |
| `FavoritosService` | Validar y registrar favoritos. |

La arquitectura mantiene separadas las responsabilidades de catálogo, carrito y favoritos.

## 3. Elementos funcionales de la PDP

El diseño contempla los siguientes elementos:

| Elemento | Fuente |
|---|---|
| Breadcrumb | Categoría y navegación del Frontend. |
| Imagen principal | `imagenUrl` |
| Galería | `imagenes[]` |
| Nombre | `nombre` |
| Precio | `precio` |
| Novedad | `novedad` |
| Oferta | `oferta` |
| Calificación | `calificacion` |
| Descripción | `descripcion` |
| Selector de colores | `colores[]` |
| Selector de tallas | `tallas[]` |
| Guía de tallas | `guiaTallas` |
| Stock por variante | `variantes[]` |
| Agregar al carrito | `CarritoController` |
| Agregar a favoritos | `FavoritosController` |
| Información comercial | Contenido informativo del Frontend. |

## 4. Consultar detalle del producto

### Endpoint

```http
GET /productos/:id
```

### Parámetro de ruta

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | integer positivo | Identificador del producto. |

Ejemplo:

```http
GET /productos/1
```

**Controller:** `ProductosController`

**Método:** `obtenerProductoPorId()`

**DTO de salida:** `ProductoDetalleResponseDto`

La operación es pública y no requiere JWT.

### Respuestas HTTP

| Código | Resultado |
|---|---|
| 200 | Producto encontrado. |
| 400 | Identificador inválido. |
| 404 | Producto inexistente. |

El Backend utiliza `IdPositivoPipe` y `ProductoExistentePipe` para validar el identificador y recuperar el producto.

## 5. ProductoDetalleResponseDto

El DTO extiende `ProductoResponseDto`, incorporando la información adicional requerida por la ficha.

### Campos generales

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | number | Identificador del producto. |
| `nombre` | string | Nombre comercial. |
| `precio` | number | Precio vigente en CLP. |
| `imagenUrl` | string | Imagen principal o portada. |
| `categoria` | string | Slug de categoría. |
| `novedad` | boolean | Indicador de nueva colección. |
| `oferta` | boolean | Indicador de oferta. |

### Campos del detalle

| Campo | Tipo | Descripción |
|---|---|---|
| `descripcion` | string | Descripción del producto. |
| `imagenes` | string[] | Galería ordenada de imágenes. |
| `calificacion` | number | Valor entre 0 y 5. |
| `colores` | string[] | Colores disponibles en el selector. |
| `tallas` | string[] | Tallas disponibles en el selector. |
| `guiaTallas` | string | Enlace a la guía de tallas. |
| `variantes` | VarianteResponseDto[] | Combinaciones de color y talla, con stock. |

### Ejemplo ilustrativo

```json
{
  "id": 1,
  "nombre": "Vestido de lino blanco",
  "precio": 29990,
  "imagenUrl": "/imagenes/productos/vestido-portada.webp",
  "categoria": "mujer",
  "novedad": true,
  "oferta": false,
  "descripcion": "Vestido de lino de corte recto.",
  "imagenes": [
    "/imagenes/productos/vestido-frontal.webp",
    "/imagenes/productos/vestido-detalle.webp"
  ],
  "calificacion": 4.5,
  "colores": ["Blanco", "Beige"],
  "tallas": ["S", "M", "L"],
  "guiaTallas": "https://www.stylenow.cl/ayuda/guia-de-tallas",
  "variantes": [
    {
      "id": 101,
      "color": "Blanco",
      "talla": "S",
      "stock": 8
    },
    {
      "id": 102,
      "color": "Blanco",
      "talla": "M",
      "stock": 5
    }
  ]
}
```

*Este JSON representa la estructura del contrato. Los valores, identificadores y URLs son ilustrativos y no deben interpretarse como registros comprobados en MySQL.*

## 6. Variantes de productos

Una variante representa una combinación específica de atributos del producto.

En StyleNow, las variantes se identifican mediante:

```text
Producto
   +
Color
   +
Talla
   =
Variante
```

Ejemplo conceptual:

```text
Vestido de lino
│
├── Blanco / S
├── Blanco / M
├── Blanco / L
├── Beige / S
├── Beige / M
└── Beige / L
```

Cada combinación puede tener su propio identificador y stock.

### VarianteResponseDto

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | number | Identificador de variante. |
| `color` | string | Color. |
| `talla` | string | Talla. |
| `stock` | number | Unidades disponibles. |

### Regla de integración

El Frontend debe encontrar la variante que corresponda a la combinación de color y talla seleccionada.

Posteriormente, utiliza su `id` para agregarla al carrito.

No debe utilizar únicamente el identificador del producto para esta operación.

## 7. Validación de stock

El stock pertenece a cada variante.

Por ejemplo:

| Variante | Stock |
|---|---:|
| Blanco / S | 8 |
| Blanco / M | 5 |
| Blanco / L | 0 |

El Frontend puede deshabilitar la selección de una variante sin disponibilidad.

Sin embargo, la validación del Frontend no sustituye la validación del Backend.

Al agregar una variante al carrito, el servicio comprueba que la cantidad solicitada no supere el stock disponible.

**Agregar productos al carrito no descuenta ni reserva inventario.**

El stock vuelve a comprobarse durante el checkout y se descuenta transaccionalmente al confirmar el pedido.

## 8. Imágenes del producto

La versión 0.3.0 diferencia entre portada y galería.

### Imagen principal

Campo:

```text
imagenUrl
```

Se utiliza para mostrar la portada del producto en las tarjetas del catálogo y en la ficha.

### Galería

Campo:

```text
imagenes[]
```

Contiene referencias a las imágenes adicionales del producto.

### Carga administrativa

```http
POST /administracion/productos/:productoId/imagenes
```

La carga utiliza `multipart/form-data` con el campo:

```text
imagen
```

Requiere JWT y el permiso administrativo:

```text
productos.imagenes.gestionar
```

### Consulta pública de imágenes

```http
GET /imagenes/productos/:archivo
```

Las imágenes publicadas pueden ser consultadas sin autenticación.

### Validaciones

El Backend admite:

- JPEG.
- PNG.
- WebP estático.
- Máximo de 5 MiB.
- Máximo de 16 millones de píxeles.

El servidor valida el contenido real de los archivos y genera sus nombres de almacenamiento.

Las imágenes se almacenan en un directorio persistente, mientras MySQL conserva sus asociaciones y metadatos.

**Importante:** agregar imágenes a la galería no reemplaza automáticamente el valor de `imagenUrl`.

## 9. Agregar al carrito

La acción **Agregar al carrito** utiliza el recurso del carrito del usuario.

### Endpoint

```http
POST /usuarios/:usuarioId/carrito/items
```

**Controller:** `CarritoController`

**DTO de entrada:** `AgregarItemCarritoDto`

### Ejemplo

```json
{
  "varianteId": 101,
  "cantidad": 1
}
```

### Validaciones

- Usuario autenticado y autorizado.
- Variante existente.
- Cantidad entera positiva.
- Stock suficiente.
- Cantidad acumulada compatible con stock.

Si la variante ya existe en el carrito, la cantidad enviada se suma a la línea correspondiente.

### Respuestas HTTP

| Código | Resultado |
|---|---|
| 201 | Variante agregada. |
| 400 | Cantidad inválida o stock insuficiente. |
| 401 | JWT ausente o inválido. |
| 404 | Usuario o variante inexistente en el contexto autorizado. |

**DTO de salida:** `CarritoResponseDto`

La respuesta contiene el carrito completo y recalculado.

## 10. Agregar a favoritos

La acción **Agregar a favoritos** utiliza el recurso del usuario.

### Endpoint

```http
POST /usuarios/:usuarioId/favoritos
```

**Controller:** `FavoritosController`

**DTO de entrada:** `AgregarFavoritoDto`

### Ejemplo

```json
{
  "productoId": 1
}
```

### Regla funcional

A diferencia del carrito, favoritos utiliza el identificador del producto.

No requiere seleccionar una variante.

El usuario guarda el producto completo, independientemente de talla o color.

### Respuestas HTTP

| Código | Resultado |
|---|---|
| 201 | Producto agregado a favoritos. |
| 400 | Identificador inválido. |
| 401 | JWT ausente o inválido. |
| 404 | Usuario o producto inexistente. |
| 409 | Producto previamente agregado. |

El Backend evita duplicar el mismo producto dentro de los favoritos del usuario.

## 11. Consultar favoritos

### Endpoint

```http
GET /usuarios/:usuarioId/favoritos
```

La operación permite recuperar los productos que el usuario ha guardado.

**DTO de salida:** `ProductoDetalleResponseDto[]`

Este endpoint requiere autenticación y autorización.

El contrato vigente no contempla una operación DELETE para retirar favoritos.

## 12. Autenticación y autorización

La ficha del producto es pública.

Por tanto:

```http
GET /productos/:id
```

No requiere autenticación.

Las operaciones de carrito y favoritos sí requieren JWT Bearer:

```http
Authorization: Bearer {accessToken}
```

El Backend comprueba la identidad del usuario y la propiedad del recurso solicitado.

El Frontend debe manejar las acciones de usuarios no autenticados, por ejemplo, dirigiéndolos al inicio de sesión antes de ejecutar operaciones privadas.

## 13. Información complementaria

La ficha puede mostrar mensajes comerciales como:

- Envío a todo Chile.
- Cambios fáciles hasta 30 días.
- Pago seguro.

Estos textos son informativos y no requieren necesariamente endpoints propios.

### Consideraciones

**Envíos**

El Backend dispone de servicios de seguimiento logístico, pero no implementa automáticamente todas las operaciones de transporte físico.

**Cambios y devoluciones**

El Backend permite registrar solicitudes relacionadas con pedidos, pero actualmente no aplica una regla automática de elegibilidad de 30 días.

**Pagos**

El checkout registra el método de pago, pero no ejecuta transacciones monetarias con una pasarela externa.

Por lo tanto, los mensajes comerciales del Frontend deben diferenciarse de las capacidades técnicas efectivamente implementadas.

## 14. Flujo funcional de la PDP

```text
Usuario
   |
   v
Abre un producto
   |
   v
GET /productos/:id
   |
   v
ProductosController
   |
   v
ProductosService
   |
   v
TypeORM / MySQL
   |
   v
ProductoDetalleResponseDto
   |
   v
Frontend renderiza ficha
   |
   +----------------------------+
   |                            |
   v                            v
Selecciona color/talla      Agregar favorito
   |                            |
   v                            v
Busca varianteId         POST /usuarios/
   |                    :usuarioId/favoritos
   v                            |
Valida selección                  v
   |                       FavoritosService
   v
Agregar al carrito
   |
   v
POST /usuarios/:usuarioId/carrito/items
   |
   v
CarritoService
   |
   v
Validación de stock
   |
   v
Carrito actualizado
```

## 15. DTO utilizados

### Entrada

| DTO | Función |
|---|---|
| `AgregarItemCarritoDto` | Agregar una variante. |
| `AgregarFavoritoDto` | Guardar un producto favorito. |

### Salida

| DTO | Función |
|---|---|
| `ProductoResponseDto` | Información general del producto. |
| `ProductoDetalleResponseDto` | Ficha completa. |
| `VarianteResponseDto` | Color, talla y stock. |
| `CarritoResponseDto` | Carrito actualizado. |
| `FavoritoResponseDto` | Confirmación de favorito agregado. |
| `ErrorResponseDto` | Errores HTTP estructurados. |

## 16. Resumen de operaciones HTTP

| Método | Endpoint | Acceso |
|---|---|---|
| GET | `/productos/:id` | Público |
| POST | `/usuarios/:usuarioId/carrito/items` | JWT |
| GET | `/usuarios/:usuarioId/favoritos` | JWT |
| POST | `/usuarios/:usuarioId/favoritos` | JWT |

**Total: 4 operaciones principales relacionadas con la ficha.**

Adicionalmente, la gestión administrativa de imágenes utiliza su propio endpoint protegido.

## 17. Decisión de arquitectura

La PDP no implementa un controlador exclusivo.

En su lugar, reutiliza los recursos de:

- Productos.
- Carrito.
- Favoritos.

Esta separación permite mantener:

- Responsabilidades independientes.
- Reutilización de lógica.
- Contratos REST consistentes.
- Validaciones centralizadas.
- Persistencia MySQL.
- Seguridad en operaciones privadas.

El Frontend se responsabiliza de la presentación y selección visual; el Backend mantiene la autoridad sobre datos comerciales, stock, autenticación y reglas de negocio.

## 18. Estado de implementación

| Funcionalidad | Estado |
|---|---|
| Consulta de producto | Implementado |
| Descripción y precio | Implementado |
| Imagen principal | Implementado |
| Galería de imágenes | Implementado |
| Calificación | Implementado como dato del catálogo |
| Colores y tallas | Implementado |
| Variantes con stock | Implementado |
| Guía de tallas | Implementado como enlace |
| Agregar al carrito | Implementado |
| Validación de stock | Implementado |
| Agregar a favoritos | Implementado |
| Consulta de favoritos | Implementado |
| Persistencia MySQL | Implementado |
| Autenticación JWT | Implementado |
| Reseñas y calificación calculada por usuarios | No implementado |
| Pago real mediante pasarela | No implementado |
| Reembolso automático | No implementado |

## 19. Referencias técnicas

- [[Repositorio StyleNow Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[ProductosController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/productos.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/productos.controller.ts)
- [[ProductoDetalleResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/producto-detalle-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/producto-detalle-response.dto.ts)
- [[VarianteResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/variante-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/variante-response.dto.ts)
- [[CarritoController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)
- [[FavoritosController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/favoritos.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/favoritos.controller.ts)
- [[Documentación de imágenes](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/p5-imagenes-productos.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/p5-imagenes-productos.md)

---

**Desarrollado por Grupo 1 — StyleNow**

**Estado Hito 3:** ficha de producto pública integrada con catálogo, variantes, galería, carrito y favoritos, utilizando persistencia MySQL y autenticación JWT para operaciones privadas.