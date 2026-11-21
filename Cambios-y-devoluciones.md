<html>
<body>
<!--StartFragment--><h1><span>Cambios y Devoluciones — Backend StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Versión:</span></strong><span> 0.3.0 — Hito 3</span><br><strong><span>Tecnologías:</span></strong><span> NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI</span><br><strong><span>Estado:</span></strong><span> Registro y consulta de solicitudes implementados. Resolución comercial y reembolsos pendientes.</span></p><div><hr></div><h2><span>1. Objetivo</span></h2><p><span>El módulo de </span><strong><span>Cambios y Devoluciones</span></strong><span> permite a los usuarios autenticados registrar y consultar solicitudes relacionadas con productos adquiridos en pedidos anteriores.</span></p><p><span>La implementación actual permite:</span></p><ul><li><p><span>Solicitar un cambio de variante de un producto comprado.</span></p></li><li><p><span>Solicitar la devolución de un producto.</span></p></li><li><p><span>Identificar el pedido y el ítem involucrado.</span></p></li><li><p><span>Registrar el motivo de la solicitud.</span></p></li><li><p><span>Especificar el método de entrega del producto.</span></p></li><li><p><span>Consultar las solicitudes de un pedido.</span></p></li><li><p><span>Consultar el detalle de una solicitud.</span></p></li><li><p><span>Consultar el historial de eventos asociados.</span></p></li></ul><p><span>Las solicitudes se almacenan en MySQL mediante repositorios TypeORM.</span></p><p><strong><span>Alcance:</span></strong><span> el sistema registra y permite consultar solicitudes, pero todavía no ejecuta automáticamente aprobaciones, reembolsos, cambios físicos ni movimientos de inventario derivados de estas solicitudes.</span></p><h2><span>2. Arquitectura del módulo</span></h2><p><span>El módulo se organiza mediante un controlador HTTP, un servicio de negocio y un contrato de repositorio conectado a MySQL.</span></p><pre><code><span>Frontend React
      |
      | HTTP / JSON + JWT Bearer
      v
CambiosDevolucionesController
      |
      v
CambiosDevolucionesService
      |
      ├── PedidosService
      |       └── Verificación del pedido e ítem
      |
      ├── ProductosService
      |       └── Validación de nueva variante
      |
      v
CambiosDevolucionesRepository
      |
      v
Adaptador TypeORM
      |
      v
MySQL 8.4</span></code></pre><p><span>El servicio valida la relación entre usuario, pedido, ítem, producto y variante.</span></p><p><span>La autenticación identifica al solicitante y el servicio verifica que la operación corresponda a un pedido de su propiedad.</span></p><h2><span>3. Componentes principales</span></h2>
Componente | Responsabilidad
-- | --
CambiosDevolucionesController | Exponer las operaciones HTTP.
CambiosDevolucionesService | Validar las reglas de negocio y coordinar solicitudes.
CambiosDevolucionesRepository | Definir las operaciones de persistencia.
PedidosService | Verificar pedidos e ítems comprados.
ProductosService | Verificar variantes del producto.
CrearCambioDevolucionDto | Validar los datos de entrada.
CambioDevolucionResponseDto | Estructurar la respuesta de una solicitud.

<p><span>Estas diferencias reflejan el contrato efectivamente implementado y no deben confundirse con funcionalidades pendientes.</span></p><h2><span>15. Limitaciones y trabajo futuro</span></h2><p><span>El módulo todavía no implementa:</span></p><ul><li><p><span>Aprobación o rechazo administrativo mediante API pública.</span></p></li><li><p><span>Ejecución de reembolsos.</span></p></li><li><p><span>Integración con pasarelas de pago.</span></p></li><li><p><span>Cambio físico o despacho automático de reemplazos.</span></p></li><li><p><span>Restitución de stock por devolución.</span></p></li><li><p><span>Validación de plazos máximos para solicitar una devolución.</span></p></li><li><p><span>Cancelación o modificación de solicitudes mediante endpoints públicos.</span></p></li><li><p><span>Reglas comerciales definitivas de elegibilidad.</span></p></li></ul><p><span>Estas capacidades requieren definición funcional, nuevas reglas de negocio y pruebas adicionales.</span></p><h2><span>16. Referencias técnicas</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio StyleNow Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/cambios-devoluciones.controller.ts"><span>CambiosDevolucionesController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/services/cambios-devoluciones.service.ts"><span>CambiosDevolucionesService</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/crear-cambio-devolucion.dto.ts"><span>CrearCambioDevolucionDto</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/cambio-devolucion-response.dto.ts"><span>CambioDevolucionResponseDto</span></a></p></li></ul><div><hr></div><p><strong><span>Estado del módulo en Hito 3:</span></strong><span> registro y consulta funcional de solicitudes mediante MySQL, autenticación JWT, validación de propiedad e idempotencia. Resolución comercial automatizada pendiente.</span></p><!--EndFragment-->
</body>
</html># Cambios y Devoluciones — Backend StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Versión:** 0.3.0 — Hito 3  
**Tecnologías:** NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI  
**Estado:** Registro y consulta de solicitudes implementados. Resolución comercial y reembolsos pendientes.

---

## 1. Objetivo

El módulo de **Cambios y Devoluciones** permite a los usuarios autenticados registrar y consultar solicitudes relacionadas con productos adquiridos en pedidos anteriores.

La implementación actual permite:

- Solicitar un cambio de variante de un producto comprado.
- Solicitar la devolución de un producto.
- Identificar el pedido y el ítem involucrado.
- Registrar el motivo de la solicitud.
- Especificar el método de entrega del producto.
- Consultar las solicitudes de un pedido.
- Consultar el detalle de una solicitud.
- Consultar el historial de eventos asociados.

Las solicitudes se almacenan en MySQL mediante repositorios TypeORM.

**Alcance:** el sistema registra y permite consultar solicitudes, pero todavía no ejecuta automáticamente aprobaciones, reembolsos, cambios físicos ni movimientos de inventario derivados de estas solicitudes.

## 2. Arquitectura del módulo

El módulo se organiza mediante un controlador HTTP, un servicio de negocio y un contrato de repositorio conectado a MySQL.

```text
Frontend React
      |
      | HTTP / JSON + JWT Bearer
      v
CambiosDevolucionesController
      |
      v
CambiosDevolucionesService
      |
      ├── PedidosService
      |       └── Verificación del pedido e ítem
      |
      ├── ProductosService
      |       └── Validación de nueva variante
      |
      v
CambiosDevolucionesRepository
      |
      v
Adaptador TypeORM
      |
      v
MySQL 8.4
```

El servicio valida la relación entre usuario, pedido, ítem, producto y variante.

La autenticación identifica al solicitante y el servicio verifica que la operación corresponda a un pedido de su propiedad.

## 3. Componentes principales

| Componente | Responsabilidad |
|---|---|
| `CambiosDevolucionesController` | Exponer las operaciones HTTP. |
| `CambiosDevolucionesService` | Validar las reglas de negocio y coordinar solicitudes. |
| `CambiosDevolucionesRepository` | Definir las operaciones de persistencia. |
| `PedidosService` | Verificar pedidos e ítems comprados. |
| `ProductosService` | Verificar variantes del producto. |
| `CrearCambioDevolucionDto` | Validar los datos de entrada. |
| `CambioDevolucionResponseDto` | Estructurar la respuesta de una solicitud. |

## 4. Endpoints implementados

Las rutas están anidadas bajo el usuario autenticado.

| Método | Endpoint | Función |
|---|---|---|
| POST | `/usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones` | Crear una solicitud. |
| GET | `/usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones` | Listar solicitudes de un pedido. |
| GET | `/usuarios/:usuarioId/cambios-devoluciones/:solicitudId` | Consultar el detalle de una solicitud. |
| GET | `/usuarios/:usuarioId/cambios-devoluciones/:solicitudId/eventos` | Consultar el historial de eventos. |

**Todas las operaciones requieren autenticación JWT Bearer.**

Las rutas históricas `/devoluciones`, `PATCH /devoluciones/:id`, `DELETE /devoluciones/:id` y `GET /devoluciones/:id/estado` no forman parte del contrato HTTP vigente.

## 5. Crear solicitud de cambio o devolución

### Endpoint

```http
POST /usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones
```

### DTO de entrada: CrearCambioDevolucionDto

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `pedidoItemId` | integer | Sí | Identificador del ítem adquirido. |
| `tipo` | string | Sí | `cambio` o `devolucion`. |
| `motivo` | string | Sí | Explicación del motivo. |
| `nuevaVarianteId` | integer | Condicional | Obligatorio para cambios; prohibido para devoluciones. |
| `metodoEntrega` | string | Sí | Forma de entrega del producto. |

El campo `pedidoItemId` se obtiene desde `items[].id` del detalle del pedido.

### Ejemplo: solicitud de cambio

```http
POST /usuarios/15/pedidos/120/cambios-devoluciones
Authorization: Bearer {accessToken}
Content-Type: application/json
```

```json
{
  "pedidoItemId": 501,
  "tipo": "cambio",
  "motivo": "La talla adquirida me quedó grande",
  "nuevaVarianteId": 92,
  "metodoEntrega": "retiro_domicilio"
}
```

El ejemplo utiliza identificadores ilustrativos. Los IDs reales deben obtenerse desde el pedido y el catálogo correspondiente.

### Ejemplo: solicitud de devolución

```json
{
  "pedidoItemId": 501,
  "tipo": "devolucion",
  "motivo": "El producto no corresponde a mis expectativas",
  "metodoEntrega": "retiro_domicilio"
}
```

Una devolución no admite `nuevaVarianteId`.

### Respuestas HTTP

| Código | Resultado |
|---|---|
| 201 | Solicitud creada correctamente. |
| 400 | Datos inválidos o incumplimiento de reglas de entrada. |
| 401 | JWT ausente, inválido o expirado. |
| 404 | Usuario, pedido, ítem o variante no encontrados en el contexto autorizado. |
| 409 | Conflicto de idempotencia cuando corresponde. |

## 6. Reglas de negocio

El servicio `CambiosDevolucionesService` verifica las siguientes condiciones:

### 6.1. Pedido perteneciente al usuario

El usuario solo puede solicitar cambios y devoluciones sobre ítems de sus propios pedidos.

No es suficiente conocer un `pedidoId` válido.

### 6.2. Ítem perteneciente al pedido

El `pedidoItemId` debe corresponder efectivamente al pedido indicado.

Esto evita solicitar devoluciones de productos que no se encuentran en la compra.

### 6.3. Cambio de variante

Para una solicitud de tipo `cambio`:

- Debe indicarse `nuevaVarianteId`.
- La nueva variante debe ser distinta de la comprada.
- Debe pertenecer al mismo producto adquirido.

Ejemplo conceptual:

```text
Producto: Vestido de lino

Variante comprada:
    Color beige — Talla M

Variante solicitada:
    Color beige — Talla L
```

### 6.4. Devolución

Para una solicitud de tipo `devolucion`:

- Se identifica el ítem comprado.
- Se registra el motivo.
- Se registra el método de entrega.
- No se permite indicar una variante de reemplazo.

### 6.5. Estado inicial

Toda solicitud nueva se registra inicialmente en estado:

```text
solicitada
```

No se descuenta ni restituye inventario como consecuencia de registrar la solicitud.

## 7. Idempotencia

El endpoint de creación admite la cabecera opcional:

```http
Idempotency-Key: {clave-unica}
```

En la persistencia MySQL, esta clave permite evitar que una misma solicitud sea creada repetidamente por reintentos del cliente.

Cuando la misma clave se reutiliza con una carga incompatible, el sistema puede responder HTTP 409.

Esta protección resulta útil frente a:

- Reintentos por problemas de conexión.
- Doble envío del formulario.
- Solicitudes HTTP repetidas.

La clave de idempotencia no reemplaza la autenticación ni la validación del pedido.

## 8. Consultar solicitudes de un pedido

### Endpoint

```http
GET /usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones
```

Devuelve las solicitudes registradas para el pedido indicado.

**DTO de salida:** `CambioDevolucionResponseDto[]`

La respuesta puede ser un arreglo vacío cuando el pedido no tiene solicitudes.

El servicio verifica previamente que el pedido pertenezca al usuario.

## 9. Consultar una solicitud

### Endpoint

```http
GET /usuarios/:usuarioId/cambios-devoluciones/:solicitudId
```

Permite recuperar el detalle de una solicitud previamente registrada.

La solicitud solamente se entrega cuando pertenece a un pedido del usuario autenticado.

### DTO de salida: CambioDevolucionResponseDto

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | integer | Identificador de la solicitud. |
| `pedidoId` | integer | Pedido asociado. |
| `pedidoItemId` | integer | Ítem del pedido. |
| `tipo` | string | Cambio o devolución. |
| `estado` | string | Estado actual. |
| `motivo` | string | Motivo registrado. |
| `nuevaVarianteId` | integer, opcional | Variante solicitada para un cambio. |
| `metodoEntrega` | string | Método de entrega indicado. |
| `fechaSolicitud` | string | Fecha ISO 8601. |

### Ejemplo ilustrativo de respuesta

```json
{
  "id": 10,
  "pedidoId": 120,
  "pedidoItemId": 501,
  "tipo": "cambio",
  "estado": "solicitada",
  "motivo": "La talla adquirida me quedó grande",
  "nuevaVarianteId": 92,
  "metodoEntrega": "retiro_domicilio",
  "fechaSolicitud": "2026-11-20T12:00:00.000Z"
}
```

El ejemplo representa la estructura del contrato, no un registro real extraído de MySQL.

## 10. Estados de las solicitudes

El dominio define los siguientes estados:

| Estado | Significado |
|---|---|
| `solicitada` | Solicitud registrada. |
| `aprobada` | Solicitud aprobada. |
| `rechazada` | Solicitud rechazada. |
| `completada` | Proceso finalizado. |

**Importante:** los estados están definidos en el dominio, pero la API pública vigente no ofrece endpoints para aprobar, rechazar o completar solicitudes.

Por tanto, no corresponde afirmar que el flujo de resolución comercial está automatizado.

## 11. Historial de eventos

### Endpoint

```http
GET /usuarios/:usuarioId/cambios-devoluciones/:solicitudId/eventos
```

Permite consultar el historial asociado a una solicitud.

Antes de consultar los eventos, el servicio verifica que el usuario tenga acceso a la solicitud.

Este recurso permite consultar trazabilidad disponible en la persistencia, sin implicar que existan operaciones públicas para ejecutar todas las transiciones comerciales.

## 12. Flujo funcional implementado

```text
Usuario autenticado
        |
        v
Consulta sus pedidos
        |
        v
Selecciona un pedido
        |
        v
Selecciona un ítem comprado
        |
        v
Elige tipo de solicitud
        |
        +-----------------------+
        |                       |
        v                       v
      Cambio                Devolución
        |                       |
        v                       v
Selecciona nueva         Registra motivo
variante válida          y método de entrega
        |                       |
        +-----------+-----------+
                    |
                    v
            Crear solicitud
                    |
                    v
   CambiosDevolucionesController
                    |
                    v
    CambiosDevolucionesService
                    |
                    v
      Validaciones de negocio
                    |
                    v
          Repositorio TypeORM
                    |
                    v
                MySQL
                    |
                    v
          Estado: solicitada
                    |
                    v
      Consulta de solicitud
          e historial
```

## 13. Seguridad

Los endpoints requieren JWT Bearer.

El sistema aplica controles de propiedad para evitar que un usuario consulte o registre solicitudes sobre compras ajenas.

Las reglas de autorización consideran:

- Identidad del usuario autenticado.
- Propiedad del pedido.
- Pertenencia del ítem al pedido.
- Relación entre producto y variante.
- Propiedad de la solicitud consultada.

El servicio no devuelve solicitudes ajenas solamente porque un identificador exista.

Los errores HTTP utilizan la estructura común `ErrorResponseDto`.

## 14. Diferencias respecto al diseño de Hito 1

La propuesta inicial de Hito 1 consideraba un recurso general `/devoluciones`, con modificación y eliminación de solicitudes.

La implementación de Hito 3 evolucionó hacia una estructura asociada al usuario y a sus pedidos.

| Diseño inicial | Implementación Hito 3 |
|---|---|
| `DevolucionesController` | `CambiosDevolucionesController` |
| `/devoluciones` | Rutas anidadas bajo `/usuarios/:usuarioId` |
| `usuarioId` dentro del body | `usuarioId` en la ruta y validación de propiedad |
| `productoId` y `varianteId` en el body | `pedidoItemId` vinculado a una compra real |
| Modificar solicitud con PATCH | No implementado públicamente |
| Eliminar solicitud con DELETE | No implementado públicamente |
| Consultar estado mediante endpoint independiente | Estado incluido en el detalle e historial disponible |
| Flujo conceptual | Registro y consulta persistentes en MySQL |

Estas diferencias reflejan el contrato efectivamente implementado y no deben confundirse con funcionalidades pendientes.

## 15. Limitaciones y trabajo futuro

El módulo todavía no implementa:

- Aprobación o rechazo administrativo mediante API pública.
- Ejecución de reembolsos.
- Integración con pasarelas de pago.
- Cambio físico o despacho automático de reemplazos.
- Restitución de stock por devolución.
- Validación de plazos máximos para solicitar una devolución.
- Cancelación o modificación de solicitudes mediante endpoints públicos.
- Reglas comerciales definitivas de elegibilidad.

Estas capacidades requieren definición funcional, nuevas reglas de negocio y pruebas adicionales.

## 16. Referencias técnicas

- [[Repositorio StyleNow Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[CambiosDevolucionesController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/cambios-devoluciones.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/cambios-devoluciones.controller.ts)
- [[CambiosDevolucionesService](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/services/cambios-devoluciones.service.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/services/cambios-devoluciones.service.ts)
- [[CrearCambioDevolucionDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/crear-cambio-devolucion.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/crear-cambio-devolucion.dto.ts)
- [[CambioDevolucionResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/cambio-devolucion-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/cambio-devolucion-response.dto.ts)

---

**Estado del módulo en Hito 3:** registro y consulta funcional de solicitudes mediante MySQL, autenticación JWT, validación de propiedad e idempotencia. Resolución comercial automatizada pendiente.
