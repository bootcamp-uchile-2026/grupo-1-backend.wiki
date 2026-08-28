# Carrito de Compras — Servicios Backend

## 1. Objetivo

La página **Carrito de Compras** permite administrar los productos seleccionados por el usuario antes de iniciar el proceso de compra.

El usuario puede:

```text
Consultar carrito
Agregar productos
Modificar cantidades
Eliminar productos
Vaciar carrito
Consultar totales
Continuar comprando
Iniciar checkout
```

---

# 2. Controller utilizado

```text
CarritoController
```

Ruta base:

```http
/usuarios/:usuarioId/carrito
```

---

# 3. Servicios HTTP

| Método | Endpoint | Función |
|---|---|---|
| GET | `/usuarios/:usuarioId/carrito` | Consultar carrito |
| POST | `/usuarios/:usuarioId/carrito/items` | Agregar producto |
| PATCH | `/usuarios/:usuarioId/carrito/items/:varianteId` | Modificar cantidad |
| DELETE | `/usuarios/:usuarioId/carrito/items/:varianteId` | Eliminar producto |
| DELETE | `/usuarios/:usuarioId/carrito/items` | Vaciar carrito |

---

# 4. Consultar carrito

```http
GET /usuarios/:usuarioId/carrito
```

### Path Parameter

```text
usuarioId
```

### DTO de salida

```text
CarritoResponseDto
```

El Backend puede devolver:

```text
id
usuarioId
items
cantidadItems
subtotal
descuento
total
```

---

# 5. Agregar producto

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

Ejemplo conceptual:

```json
{
  "varianteId": 24,
  "cantidad": 1
}
```

La variante permite identificar exactamente la combinación seleccionada.

Por ejemplo:

```text
Producto: Vestido Lino
Color: Beige
Talla: M
```

### DTO de salida

```text
CarritoResponseDto
```

### Código HTTP esperado

```text
201 Created
```

---

# 6. Modificar cantidad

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

Ejemplo:

```json
{
  "cantidad": 2
}
```

### DTO de salida

```text
CarritoResponseDto
```

### Código esperado

```text
200 OK
```

---

# 7. Eliminar producto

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

### Código esperado

```text
200 OK
```

Se utiliza `200 OK` porque el Backend puede devolver el carrito actualizado después de eliminar el producto.

---

# 8. Vaciar carrito

```http
DELETE /usuarios/:usuarioId/carrito/items
```

Permite eliminar todos los productos del carrito.

### Path Parameter

```text
usuarioId
```

### DTO de salida

```text
CarritoResponseDto
```

### Código esperado

```text
200 OK
```

---

# 9. Cálculos del carrito

Los valores monetarios deben calcularse o validarse en Backend.

```text
subtotal
descuentos
total
cantidadItems
```

El Frontend puede mostrarlos, pero no debe considerarse fuente autoritativa para determinar el monto final.

Ejemplo:

```text
Carrito
│
├── Item 1
│   ├── precio
│   └── cantidad
│
├── Item 2
│   ├── precio
│   └── cantidad
│
├── Subtotal
├── Descuento
└── Total
```

---

# 10. ItemCarritoResponseDto

Cada línea del carrito puede contener:

```text
varianteId
productoId
nombreProducto
imagenUrl
color
talla
precioUnitario
cantidad
subtotal
stockDisponible
```

---

# 11. DTOs utilizados

## DTOs de entrada

```text
AgregarItemCarritoDto
ActualizarCantidadDto
```

## DTOs de salida

```text
CarritoResponseDto
ItemCarritoResponseDto
```

---

# 12. Validaciones Backend

Al agregar o modificar productos se deben contemplar validaciones como:

```text
Usuario existente
Producto existente
Variante existente
Cantidad válida
Stock disponible
Producto activo
Precio vigente
```

Ejemplos de errores:

```text
400 Bad Request
404 Not Found
```

---

# 13. Continuar comprando

La acción:

```text
Continuar comprando
```

no requiere un servicio Backend.

El Frontend simplemente navega nuevamente hacia el catálogo.

---

# 14. Proceder al pago

La acción:

```text
Proceder al pago
```

debe iniciar posteriormente el flujo:

```text
Carrito
   ↓
Checkout
   ↓
Dirección / Despacho
   ↓
Pago
   ↓
Orden
```

Los servicios de:

```text
CheckoutController
OrdenesController
PagosController
DireccionesController
```

se documentarán independientemente.

No deben incorporarse al `CarritoController`.

---

# 15. Resumen de operaciones

```text
CarritoController
│
├── GET     consultar carrito
├── POST    agregar item
├── PATCH   modificar cantidad
├── DELETE  eliminar item
└── DELETE  vaciar carrito
```

Total:

```text
5 operaciones HTTP principales
```

---

# 16. Flujo Backend

```text
CARRITO DE COMPRAS
│
├── Cargar carrito
│   └── GET /usuarios/:usuarioId/carrito
│
├── Agregar producto
│   └── POST /usuarios/:usuarioId/carrito/items
│
├── Cambiar cantidad
│   └── PATCH /usuarios/:usuarioId/carrito/items/:varianteId
│
├── Eliminar producto
│   └── DELETE /usuarios/:usuarioId/carrito/items/:varianteId
│
├── Vaciar carrito
│   └── DELETE /usuarios/:usuarioId/carrito/items
│
└── Proceder al pago
    └── Navegar a Checkout
```

---

# 17. Decisión de arquitectura

El `CarritoController` administra exclusivamente el estado del carrito.

No debe asumir responsabilidades correspondientes a:

```text
Pago
Creación definitiva de orden
Despacho
Direcciones
Autenticación
Catálogo
```

Estas funcionalidades pertenecen a módulos independientes.