# API y Endpoints — StyleNow 0.3.0

**Base local predeterminada:** `http://localhost:3000`  
**Swagger:** `/api` · **Especificación JSON:** `/api-json`  
**Importante:** `/api` corresponde a Swagger, **no** a un prefijo global de recursos.

## 1. Convenciones

- Intercambio JSON por HTTPS en entornos expuestos a Internet.
- Rutas públicas: consulta de catálogo y contenido, registro e inicio de sesión.
- Rutas privadas: JWT Bearer más validación de propiedad o permiso adicional.
- Identificadores: enteros positivos; errores comunes: 400, 401, 403, 404 y 409 según contrato.
- Los filtros del catálogo no crean nuevos endpoints: se envían como query parameters.

## 2. Catálogo público

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/productos` | Catálogo paginado y filtrable. |
| GET | `/productos/:id` | Ficha de producto, variantes y galería. |
| GET | `/categorias` | Categorías; admite `destacada=true`. |
| GET | `/colecciones` | Colecciones editoriales. |
| GET | `/posts` | Publicaciones de Comunidad (solo lectura). |
| GET | `/looks` | Looks públicos paginados. |
| GET | `/looks/:lookId` | Detalle de look. |
| GET | `/imagenes/productos/:archivo` | Imagen publicada. |

`GET /productos` admite `search`, `categoria`, `talla`, `color`, `precioMin`, `precioMax`, `novedad`, `oferta`, `orden`, `pagina` y `limite`. Devuelve `ProductosPaginadosResponseDto`, no un arreglo desnudo.

## 3. Identidad y perfil

| Método | Ruta | Acceso |
|---|---|---|
| POST | `/auth/registro` | Público |
| POST | `/auth/login` | Público |
| POST | `/auth/logout` | Público; no revoca JWT |
| GET | `/usuarios/:usuarioId` | JWT y propiedad |
| PATCH | `/usuarios/:usuarioId` | JWT y propiedad |
| PATCH | `/usuarios/:usuarioId/contrasena` | JWT y propiedad |

**No existe** `GET /auth/me`. La respuesta del login incluye `usuario` y `accessToken`.

## 4. Carrito y favoritos

| Método | Ruta | Operación |
|---|---|---|
| GET | `/usuarios/:usuarioId/carrito` | Obtener carrito. |
| POST | `/usuarios/:usuarioId/carrito/items` | Agregar variante. |
| PATCH | `/usuarios/:usuarioId/carrito/items/:varianteId` | Cambiar cantidad. |
| DELETE | `/usuarios/:usuarioId/carrito/items/:varianteId` | Quitar línea. |
| GET | `/usuarios/:usuarioId/favoritos` | Listar favoritos. |
| POST | `/usuarios/:usuarioId/favoritos` | Agregar producto. |

No existen en el contrato actual los endpoints de vaciado global de carrito ni eliminación de favorito. El carrito utiliza `varianteId`; favoritos utiliza `productoId`.

## 5. Pedidos y posventa

| Método | Ruta | Operación |
|---|---|---|
| POST | `/pedidos` | Checkout transaccional. |
| GET | `/usuarios/:usuarioId/pedidos` | Historial. |
| GET | `/usuarios/:usuarioId/pedidos/:pedidoId` | Detalle. |
| POST | `/usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones` | Solicitar cambio/devolución. |
| GET | `/usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones` | Listar solicitudes. |
| GET | `/usuarios/:usuarioId/cambios-devoluciones/:solicitudId` | Detalle de solicitud. |
| GET | `/usuarios/:usuarioId/cambios-devoluciones/:solicitudId/eventos` | Historial. |

El checkout descuenta stock y vacía el carrito. **No ejecuta pagos reales.** Posventa no ejecuta reembolsos ni aprobaciones mediante API pública.

## 6. Looks y alertas

| Método | Ruta | Operación |
|---|---|---|
| POST | `/looks` | Crear look (JWT). |
| POST | `/usuarios/:usuarioId/looks` | Guardar look existente (JWT). |
| GET | `/usuarios/:usuarioId/alertas` | Listar alertas. |
| POST | `/usuarios/:usuarioId/alertas/precio` | Registrar interés por precio. |
| POST | `/usuarios/:usuarioId/alertas/reposicion` | Registrar reposición. |
| DELETE | `/usuarios/:usuarioId/alertas/:alertaId` | Eliminar alerta. |

Las alertas registran datos; **no envían notificaciones**.

## 7. Logística e imágenes administrativas

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/usuarios/:usuarioId/pedidos/:pedidoId/seguimiento` | Seguimiento de pedido. |
| POST | `/usuarios/:usuarioId/pedidos/:pedidoId/cancelacion` | Cancelación comercial. |
| POST | `/operaciones/pedidos/:pedidoId/envio` | Crear envío (operador autorizado). |
| PATCH | `/operaciones/pedidos/:pedidoId/envio` | Cambiar estado (operador autorizado). |
| POST | `/administracion/productos/:productoId/imagenes` | Cargar imagen `multipart`, campo `imagen`, permiso SQL. |

Las direcciones tienen rutas propias de usuario documentadas en Swagger; consultar allí sus parámetros y DTO exactos antes de integrarlas.

## 8. Ejemplos

```http
GET /productos?categoria=mujer&oferta=true&pagina=1&limite=12
```

```http
GET /usuarios/1/carrito
Authorization: Bearer {accessToken}
```

```json
{"varianteId": 101, "cantidad": 1}
```

> Los IDs de ejemplo no acreditan registros existentes. Contrastar contra la base del entorno utilizado.

## 9. Fuente verificable

Para el inventario exhaustivo, códigos y esquemas de cada ruta, consultar [ENDPOINTS_H3.md](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENDPOINTS_H3.md) y la especificación Swagger del **artefacto realmente desplegado**. No asumir que un servidor remoto ejecuta 0.3.0 solo porque sus rutas se parecen.
