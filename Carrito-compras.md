<html>
<body>
<!--StartFragment--><h1><span>Carrito de Compras — Servicios Backend StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Versión:</span></strong><span> 0.3.0 — Hito 3</span><br><strong><span>Tecnologías:</span></strong><span> NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI</span><br><strong><span>Estado:</span></strong><span> Implementado y validado mediante pruebas automatizadas.</span></p><div><hr></div><h2><span>1. Objetivo</span></h2><p><span>El módulo </span><strong><span>Carrito de Compras</span></strong><span> permite a los usuarios autenticados administrar los productos seleccionados antes de confirmar una compra.</span></p><p><span>Las funcionalidades implementadas son:</span></p><ul><li><p><span>Consultar el carrito del usuario.</span></p></li><li><p><span>Agregar variantes de productos.</span></p></li><li><p><span>Modificar cantidades.</span></p></li><li><p><span>Eliminar productos del carrito.</span></p></li><li><p><span>Consultar precios vigentes y subtotales.</span></p></li><li><p><span>Consultar la cantidad total de unidades.</span></p></li><li><p><span>Validar disponibilidad de stock.</span></p></li><li><p><span>Continuar comprando.</span></p></li><li><p><span>Iniciar el checkout mediante el módulo de pedidos.</span></p></li></ul><p><span>El Backend mantiene el carrito asociado a su propietario y persiste sus datos en MySQL mediante TypeORM.</span></p><h2><span>2. Arquitectura Backend</span></h2><p><span>El módulo se organiza mediante el siguiente flujo:</span></p><pre><code><span>Frontend React
      |
      | HTTP + JWT Bearer
      v
CarritoController
      |
      v
CarritoService
      |
      v
Puerto de repositorio
      |
      v
Adaptador TypeORM
      |
      v
MySQL 8.4</span></code></pre><h3><span>Responsabilidades</span></h3>
Componente | Responsabilidad
-- | --
CarritoController | Recibir solicitudes HTTP.
CarritoService | Ejecutar las reglas de negocio.
Repositorio de carrito | Gestionar la persistencia.
AgregarItemCarritoDto | Validar productos y cantidades de entrada.
ActualizarCantidadDto | Validar cambios de cantidad.
CarritoResponseDto | Entregar el carrito completo.
ItemCarritoResponseDto | Representar cada línea del carrito.

<p><span>Los errores utilizan el contrato común </span><code><span>ErrorResponseDto</span></code><span>.</span></p><h2><span>14. Continuar comprando</span></h2><p><span>La acción </span><strong><span>Continuar comprando</span></strong><span> no requiere un endpoint Backend adicional.</span></p><p><span>El Frontend simplemente navega hacia el catálogo:</span></p><pre><code><span>GET /productos</span></code></pre><p><span>El carrito permanece asociado al usuario y conserva las líneas existentes.</span></p><h2><span>15. Proceder al checkout</span></h2><p><span>El checkout está implementado en el módulo de pedidos.</span></p><h3><span>Endpoint</span></h3><pre><code><span>POST /pedidos</span></code></pre><p><strong><span>Controller:</span></strong><span> </span><code><span>PedidosController</span></code></p><p><strong><span>DTO de entrada:</span></strong><span> </span><code><span>CrearPedidoDto</span></code></p><p><span>El checkout recibe el identificador </span><code><span>carritoId</span></code><span> y los datos requeridos por el contrato de creación de pedido.</span></p><h3><span>Flujo</span></h3><pre><code><span>Carrito de compras
        |
        v
Usuario confirma compra
        |
        v
POST /pedidos
        |
        v
PedidosController
        |
        v
PedidosService
        |
        v
Validar propiedad del carrito
        |
        v
Revalidar stock y precios
        |
        v
Transacción MySQL
        |
        ├── Crear pedido e ítems
        |
        ├── Descontar stock
        |
        └── Vaciar carrito
        |
        v
Confirmación del pedido</span></code></pre><h3><span>Características</span></h3><ul><li><p><span>Revalida precios y disponibilidad.</span></p></li><li><p><span>Registra precios históricos de los productos comprados.</span></p></li><li><p><span>Descuenta inventario transaccionalmente.</span></p></li><li><p><span>Vacía el carrito al confirmar el pedido.</span></p></li><li><p><span>Utiliza transacciones TypeORM y rollback ante fallos.</span></p></li><li><p><span>Admite la cabecera opcional </span><code><span>Idempotency-Key</span></code><span> para controlar reintentos.</span></p></li></ul><p><span>El sistema no ejecuta pagos reales mediante una pasarela de pago.</span></p><p><span>No se implementan controladores independientes </span><code><span>CheckoutController</span></code><span>, </span><code><span>OrdenesController</span></code><span> o </span><code><span>PagosController</span></code><span> en este flujo.</span></p><h2><span>16. Seguridad y persistencia</span></h2><p><span>El Backend aplica JWT Bearer y restricciones de propiedad.</span></p><p><span>Cada carrito pertenece a un usuario.</span></p><p><span>Las operaciones privadas impiden que un usuario consulte o modifique el carrito de otro.</span></p><p><span>Los datos persisten en MySQL mediante adaptadores TypeORM.</span></p><p><span>La implementación SQL-only no utiliza repositorios dummy como fallback operativo.</span></p><h3><span>Integridad comercial</span></h3><p><span>El carrito no descuenta stock de manera anticipada.</span></p><p><span>El stock se verifica al agregar o modificar líneas, pero se revalida al confirmar la compra.</span></p><p><span>Esto evita considerar el carrito como una reserva definitiva de inventario.</span></p><h2><span>17. Resumen de operaciones</span></h2><pre><code><span>CARRITO DE COMPRAS
│
├── GET /usuarios/:usuarioId/carrito
│   └── Consultar carrito
│
├── POST /usuarios/:usuarioId/carrito/items
│   └── Agregar variante
│
├── PATCH /usuarios/:usuarioId/carrito/items/:varianteId
│   └── Modificar cantidad
│
├── DELETE /usuarios/:usuarioId/carrito/items/:varianteId
│   └── Eliminar línea
│
└── CHECKOUT — PedidosController
    └── POST /pedidos
        └── Confirmar pedido</span></code></pre><p><strong><span>CarritoController: 4 operaciones HTTP.</span></strong></p><p><span>El checkout constituye una operación adicional perteneciente a </span><code><span>PedidosController</span></code><span>.</span></p><h2><span>18. Decisión de arquitectura</span></h2><p><span>El </span><code><span>CarritoController</span></code><span> administra exclusivamente el estado del carrito.</span></p><p><span>No asume responsabilidades relacionadas con:</span></p><ul><li><p><span>Pagos.</span></p></li><li><p><span>Creación definitiva de pedidos.</span></p></li><li><p><span>Logística y despachos.</span></p></li><li><p><span>Direcciones del usuario.</span></p></li><li><p><span>Autenticación.</span></p></li><li><p><span>Administración de catálogo.</span></p></li></ul><p><span>Cada funcionalidad pertenece a su respectivo módulo.</span></p><p><span>Esta separación permite mantener servicios reutilizables y reglas de negocio independientes.</span></p><h2><span>19. Referencias técnicas</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio StyleNow Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts"><span>CarritoController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/carrito-response.dto.ts"><span>CarritoResponseDto</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/item-carrito-response.dto.ts"><span>ItemCarritoResponseDto</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/pedidos.controller.ts"><span>PedidosController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md"><span>README técnico</span></a></p></li></ul><div><hr></div><p><strong><span>Desarrollado por Grupo 1 — StyleNow</span></strong></p><p><strong><span>Estado Hito 3:</span></strong><span> carrito persistente, protegido mediante JWT, con validaciones de stock, cálculos Backend e integración con checkout transaccional.</span></p><!--EndFragment-->
</body>
</html># Carrito de Compras — Servicios Backend StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Versión:** 0.3.0 — Hito 3  
**Tecnologías:** NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI  
**Estado:** Implementado y validado mediante pruebas automatizadas.

---

## 1. Objetivo

El módulo **Carrito de Compras** permite a los usuarios autenticados administrar los productos seleccionados antes de confirmar una compra.

Las funcionalidades implementadas son:

- Consultar el carrito del usuario.
- Agregar variantes de productos.
- Modificar cantidades.
- Eliminar productos del carrito.
- Consultar precios vigentes y subtotales.
- Consultar la cantidad total de unidades.
- Validar disponibilidad de stock.
- Continuar comprando.
- Iniciar el checkout mediante el módulo de pedidos.

El Backend mantiene el carrito asociado a su propietario y persiste sus datos en MySQL mediante TypeORM.

## 2. Arquitectura Backend

El módulo se organiza mediante el siguiente flujo:

```text
Frontend React
      |
      | HTTP + JWT Bearer
      v
CarritoController
      |
      v
CarritoService
      |
      v
Puerto de repositorio
      |
      v
Adaptador TypeORM
      |
      v
MySQL 8.4
```

### Responsabilidades

| Componente | Responsabilidad |
|---|---|
| `CarritoController` | Recibir solicitudes HTTP. |
| `CarritoService` | Ejecutar las reglas de negocio. |
| Repositorio de carrito | Gestionar la persistencia. |
| `AgregarItemCarritoDto` | Validar productos y cantidades de entrada. |
| `ActualizarCantidadDto` | Validar cambios de cantidad. |
| `CarritoResponseDto` | Entregar el carrito completo. |
| `ItemCarritoResponseDto` | Representar cada línea del carrito. |

El controlador no gestiona pagos, despachos ni confirmación de pedidos.

## 3. Ruta base

```http
/usuarios/:usuarioId/carrito
```

El parámetro `usuarioId` identifica al propietario del carrito.

Todas las operaciones requieren autenticación mediante JWT Bearer.

```http
Authorization: Bearer {accessToken}
```

La autenticación y la comprobación de propiedad impiden que un usuario gestione el carrito de otro.

## 4. Operaciones HTTP implementadas

| Método | Endpoint | Función |
|---|---|---|
| GET | `/usuarios/:usuarioId/carrito` | Consultar carrito. |
| POST | `/usuarios/:usuarioId/carrito/items` | Agregar variante. |
| PATCH | `/usuarios/:usuarioId/carrito/items/:varianteId` | Modificar cantidad. |
| DELETE | `/usuarios/:usuarioId/carrito/items/:varianteId` | Eliminar una línea. |

**Total: 4 operaciones HTTP.**

La ruta histórica `DELETE /usuarios/:usuarioId/carrito/items` para vaciar todo el carrito no está implementada.

El carrito se vacía automáticamente cuando un checkout se confirma correctamente mediante el módulo de pedidos.

## 5. Consultar carrito

### Endpoint

```http
GET /usuarios/:usuarioId/carrito
```

**Parámetro de ruta:** `usuarioId`

**DTO de salida:** `CarritoResponseDto`

### Estructura de respuesta

El Backend entrega:

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | integer | Identificador propio del carrito. |
| `usuarioId` | integer | Usuario propietario. |
| `items` | array | Variantes agregadas. |
| `cantidadTotal` | integer | Total de unidades. |
| `subtotal` | number | Subtotal calculado en CLP. |

### Ejemplo de respuesta

```json
{
  "id": 1,
  "usuarioId": 15,
  "items": [
    {
      "productoId": 1,
      "varianteId": 24,
      "nombre": "Vestido de lino",
      "imagenUrl": "/imagenes/productos/ejemplo.webp",
      "talla": "M",
      "color": "Beige",
      "precioUnitario": 29990,
      "cantidad": 2,
      "subtotal": 59980
    }
  ],
  "cantidadTotal": 2,
  "subtotal": 59980
}
```

*Ejemplo ilustrativo del contrato. Los identificadores y la URL no representan necesariamente datos existentes.*

Si el carrito está vacío, `items` devuelve un arreglo vacío y los totales calculados corresponden a cero.

El contrato actual no incluye campos independientes `descuento` ni `total`.

## 6. Agregar producto al carrito

### Endpoint

```http
POST /usuarios/:usuarioId/carrito/items
```

### DTO de entrada

`AgregarItemCarritoDto`

```json
{
  "varianteId": 24,
  "cantidad": 1
}
```

| Campo | Tipo | Validación |
|---|---|---|
| `varianteId` | integer | Entero positivo. |
| `cantidad` | integer | Entero positivo. |

La variante identifica exactamente la combinación elegida.

Ejemplo:

```text
Producto: Vestido de lino
Color: Beige
Talla: M
VarianteId: 24
```

### Reglas de negocio

- La variante debe existir.
- Debe existir stock suficiente.
- La cantidad debe ser mayor que cero.
- Si la variante ya está agregada, se incrementa la cantidad.
- La cantidad acumulada no puede superar el stock disponible.
- El carrito se recalcula después de agregar la variante.

**Respuesta exitosa:** HTTP 201 Created.

**DTO de salida:** `CarritoResponseDto`.

Agregar un producto al carrito no reserva ni descuenta inventario.

## 7. Modificar cantidad

### Endpoint

```http
PATCH /usuarios/:usuarioId/carrito/items/:varianteId
```

### DTO de entrada

`ActualizarCantidadDto`

```json
{
  "cantidad": 2
}
```

### Comportamiento

El valor recibido reemplaza la cantidad actual de la línea.

No se suma a la cantidad anterior.

El Backend comprueba:

- Que la variante se encuentre en el carrito.
- Que la nueva cantidad sea un entero positivo.
- Que exista suficiente stock.

**Respuesta exitosa:** HTTP 200 OK.

**DTO de salida:** `CarritoResponseDto`.

Para eliminar una línea no debe enviarse cantidad cero; se utiliza el endpoint DELETE correspondiente.

## 8. Eliminar producto del carrito

### Endpoint

```http
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

### Parámetros

| Parámetro | Descripción |
|---|---|
| `usuarioId` | Propietario del carrito. |
| `varianteId` | Variante que identifica la línea. |

El Backend elimina la línea seleccionada y devuelve el carrito actualizado.

**Respuesta exitosa:** HTTP 200 OK.

Se devuelve HTTP 200 en lugar de 204 porque el Frontend necesita recibir el carrito recalculado.

Esto permite actualizar inmediatamente:

- El contador del carrito.
- Las líneas visibles.
- El subtotal.
- El estado de carrito vacío.

## 9. Vaciar carrito

### Estado de implementación

No existe un endpoint específico para vaciar todas las líneas mediante una sola solicitud DELETE.

Actualmente existen dos alternativas funcionales:

**Eliminar líneas individualmente**

El Frontend puede solicitar la eliminación de cada variante mediante:

```http
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

**Confirmar un pedido**

Cuando el checkout se confirma correctamente mediante `POST /pedidos`, el Backend convierte el carrito en un pedido y lo vacía dentro del proceso transaccional.

No se debe crear un pedido únicamente con el propósito de vaciar un carrito.

La incorporación de un endpoint específico para vaciar todas las líneas puede considerarse una mejora futura.

## 10. Cálculos del carrito

Los cálculos monetarios se realizan en el Backend.

Cada línea utiliza:

```text
Subtotal de línea = Precio unitario vigente × Cantidad
```

El subtotal general corresponde a la suma de los subtotales individuales.

```text
CARRITO
│
├── Item 1
│   ├── Precio unitario
│   ├── Cantidad
│   └── Subtotal
│
├── Item 2
│   ├── Precio unitario
│   ├── Cantidad
│   └── Subtotal
│
├── Cantidad total de unidades
│
└── Subtotal general
```

El Frontend puede presentar estos valores, pero no constituye la fuente autoritativa para determinar precios comerciales.

Los descuentos, pagos y cargos adicionales no forman parte del contrato actual de `CarritoResponseDto`.

## 11. ItemCarritoResponseDto

Cada línea del carrito contiene:

| Campo | Tipo | Descripción |
|---|---|---|
| `productoId` | integer | Identificador del producto. |
| `varianteId` | integer | Variante seleccionada. |
| `nombre` | string | Nombre del producto. |
| `imagenUrl` | string | Imagen de la línea. |
| `talla` | string | Talla seleccionada. |
| `color` | string | Color seleccionado. |
| `precioUnitario` | number | Precio vigente en CLP. |
| `cantidad` | integer | Unidades agregadas. |
| `subtotal` | number | Subtotal calculado por el Backend. |

El DTO entrega los datos necesarios para renderizar el carrito sin volver a consultar la ficha completa de cada producto.

El contrato no incluye un campo `stockDisponible` en cada línea.

El stock se valida mediante las reglas de negocio al agregar o modificar cantidades.

## 12. DTO utilizados

### DTO de entrada

| DTO | Operación |
|---|---|
| `AgregarItemCarritoDto` | Agregar una variante. |
| `ActualizarCantidadDto` | Modificar la cantidad. |

### DTO de salida

| DTO | Función |
|---|---|
| `CarritoResponseDto` | Respuesta completa del carrito. |
| `ItemCarritoResponseDto` | Información de cada línea. |
| `ErrorResponseDto` | Errores HTTP estructurados. |

Todas las operaciones del carrito devuelven `CarritoResponseDto` cuando finalizan exitosamente.

## 13. Validaciones y errores

El módulo contempla validaciones de:

- Identificadores enteros positivos.
- Existencia del usuario.
- Existencia de la variante.
- Propiedad del carrito.
- Cantidades válidas.
- Stock disponible.
- Existencia de una línea antes de modificarla o eliminarla.

### Códigos HTTP principales

| Código | Significado |
|---|---|
| 200 | Consulta, modificación o eliminación exitosa. |
| 201 | Variante agregada. |
| 400 | Datos inválidos o cantidad incompatible con stock. |
| 401 | Token ausente, inválido o expirado. |
| 404 | Usuario, variante o línea no encontrada en el contexto autorizado. |

Los errores utilizan el contrato común `ErrorResponseDto`.

## 14. Continuar comprando

La acción **Continuar comprando** no requiere un endpoint Backend adicional.

El Frontend simplemente navega hacia el catálogo:

```http
GET /productos
```

El carrito permanece asociado al usuario y conserva las líneas existentes.

## 15. Proceder al checkout

El checkout está implementado en el módulo de pedidos.

### Endpoint

```http
POST /pedidos
```

**Controller:** `PedidosController`

**DTO de entrada:** `CrearPedidoDto`

El checkout recibe el identificador `carritoId` y los datos requeridos por el contrato de creación de pedido.

### Flujo

```text
Carrito de compras
        |
        v
Usuario confirma compra
        |
        v
POST /pedidos
        |
        v
PedidosController
        |
        v
PedidosService
        |
        v
Validar propiedad del carrito
        |
        v
Revalidar stock y precios
        |
        v
Transacción MySQL
        |
        ├── Crear pedido e ítems
        |
        ├── Descontar stock
        |
        └── Vaciar carrito
        |
        v
Confirmación del pedido
```

### Características

- Revalida precios y disponibilidad.
- Registra precios históricos de los productos comprados.
- Descuenta inventario transaccionalmente.
- Vacía el carrito al confirmar el pedido.
- Utiliza transacciones TypeORM y rollback ante fallos.
- Admite la cabecera opcional `Idempotency-Key` para controlar reintentos.

El sistema no ejecuta pagos reales mediante una pasarela de pago.

No se implementan controladores independientes `CheckoutController`, `OrdenesController` o `PagosController` en este flujo.

## 16. Seguridad y persistencia

El Backend aplica JWT Bearer y restricciones de propiedad.

Cada carrito pertenece a un usuario.

Las operaciones privadas impiden que un usuario consulte o modifique el carrito de otro.

Los datos persisten en MySQL mediante adaptadores TypeORM.

La implementación SQL-only no utiliza repositorios dummy como fallback operativo.

### Integridad comercial

El carrito no descuenta stock de manera anticipada.

El stock se verifica al agregar o modificar líneas, pero se revalida al confirmar la compra.

Esto evita considerar el carrito como una reserva definitiva de inventario.

## 17. Resumen de operaciones

```text
CARRITO DE COMPRAS
│
├── GET /usuarios/:usuarioId/carrito
│   └── Consultar carrito
│
├── POST /usuarios/:usuarioId/carrito/items
│   └── Agregar variante
│
├── PATCH /usuarios/:usuarioId/carrito/items/:varianteId
│   └── Modificar cantidad
│
├── DELETE /usuarios/:usuarioId/carrito/items/:varianteId
│   └── Eliminar línea
│
└── CHECKOUT — PedidosController
    └── POST /pedidos
        └── Confirmar pedido
```

**CarritoController: 4 operaciones HTTP.**

El checkout constituye una operación adicional perteneciente a `PedidosController`.

## 18. Decisión de arquitectura

El `CarritoController` administra exclusivamente el estado del carrito.

No asume responsabilidades relacionadas con:

- Pagos.
- Creación definitiva de pedidos.
- Logística y despachos.
- Direcciones del usuario.
- Autenticación.
- Administración de catálogo.

Cada funcionalidad pertenece a su respectivo módulo.

Esta separación permite mantener servicios reutilizables y reglas de negocio independientes.

## 19. Referencias técnicas

- [[Repositorio StyleNow Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[CarritoController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)
- [[CarritoResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/carrito-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/carrito-response.dto.ts)
- [[ItemCarritoResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/item-carrito-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/item-carrito-response.dto.ts)
- [[PedidosController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/pedidos.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/pedidos.controller.ts)
- [[README técnico](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)

---

**Desarrollado por Grupo 1 — StyleNow**

**Estado Hito 3:** carrito persistente, protegido mediante JWT, con validaciones de stock, cálculos Backend e integración con checkout transaccional.