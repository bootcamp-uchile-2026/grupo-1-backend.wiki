# Ficha de Producto — Backend

## Objetivo

La ficha de producto (PDP) permite consultar información detallada de un producto y ejecutar acciones relacionadas con carrito y favoritos.

---

## Elementos observados

El wireframe contiene:

- Breadcrumb de navegación
- Imagen principal
- Imágenes secundarias
- Indicador de producto nuevo
- Nombre
- Precio
- Calificación
- Descripción
- Color
- Selección de color
- Talla
- Selección de talla
- Guía de tallas
- Agregar al carrito
- Agregar a favoritos
- Información de envío
- Información de cambios
- Información de pago

---

## Recursos Backend involucrados

La pantalla no necesita un `PdpController`.

PDP es una pantalla que consume diferentes recursos:

```text
PDP
 │
 ├── Productos
 │
 ├── Carrito
 │
 └── Favoritos
```

---

## Consultar producto

```http
GET /productos/:id
```

### Path parameter

| Parámetro | Tipo | Descripción |
|---|---|---|
| `id` | number | Identificador del producto |

### Respuesta

Utiliza:

```text
ProductoDetalleResponseDto
```

---

## Variantes

La selección de:

```text
Color + Talla
```

representa una variante del producto.

Ejemplo conceptual:

```text
Vestido Lino
 │
 ├── Beige / XS
 ├── Beige / S
 ├── Beige / M
 ├── Beige / L
 └── Beige / XL
```

Las variantes pueden representarse mediante:

```text
VarianteResponseDto
```

---

## Agregar al carrito

La acción:

> AGREGAR AL CARRITO

requiere:

```http
POST /usuarios/:usuarioId/carrito/items
```

DTO de entrada:

```text
AgregarItemCarritoDto
```

La selección realizada en PDP determina la variante agregada.

---

## Agregar a favoritos

La acción:

> AGREGAR A FAVORITOS

requiere una operación asociada al recurso Favoritos.

```http
POST /usuarios/:usuarioId/favoritos
```

---

## Información complementaria

La pantalla también muestra:

- Envío a todo Chile
- Cambios fáciles hasta 30 días
- Pago seguro

Estos elementos son informativos.

No implican automáticamente la creación de endpoints independientes.