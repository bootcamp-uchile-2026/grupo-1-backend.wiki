# DTOs — Contratos HTTP y validación StyleNow 0.3.0

## 1. Qué es un DTO

Un **Data Transfer Object** define qué datos recibe o devuelve la API. Los DTO de entrada se validan con `class-validator` y `class-transformer`; los DTO de salida documentan los campos públicos y evitan exponer detalles internos de persistencia.

## 2. DTO de entrada principales

| DTO | Uso | Campos representativos |
|---|---|---|
| `FiltrarProductosDto` | `GET /productos` | `search`, `categoria`, `talla`, `color`, `precioMin`, `precioMax`, `novedad`, `oferta`, `orden`, `pagina`, `limite` |
| `FiltrarCategoriasDto` | `GET /categorias` | `destacada` |
| `RegistrarUsuarioDto` | Registro | `nombre`, `correoElectronico`, `contrasena` |
| `LoginDto` | Login | `correoElectronico`, `contrasena` |
| `AgregarItemCarritoDto` | Agregar variante | `varianteId`, `cantidad` |
| `ActualizarCantidadDto` | Modificar línea | `cantidad` |
| `AgregarFavoritoDto` | Guardar favorito | `productoId` |
| `CrearPedidoDto` | Checkout | `carritoId`, `contacto`, `direccion`, `metodoPago`, `direccionId?` |
| `CrearCambioDevolucionDto` | Posventa | `pedidoItemId`, `tipo`, `motivo`, `metodoEntrega`, `nuevaVarianteId?` |
| `CrearLookDto` | Composición de looks | Productos y variantes solicitados |

## 3. DTO de salida principales

| DTO | Datos que publica |
|---|---|
| `ProductosPaginadosResponseDto` | `productos[]`, `pagina`, `limite`, `total` |
| `ProductoResponseDto` | `id`, `nombre`, `precio`, `imagenUrl`, `categoria`, `novedad`, `oferta` |
| `ProductoDetalleResponseDto` | Lo anterior más `descripcion`, `imagenes[]`, `calificacion`, `colores[]`, `tallas[]`, `guiaTallas`, `variantes[]` |
| `VarianteResponseDto` | `id`, `color`, `talla`, `stock` |
| `CategoriaResponseDto` | `id`, `nombre`, `slug`, `imagenUrl`, `destacada` |
| `ColeccionResponseDto` | `id`, `nombre`, `descripcion`, `imagenUrl` |
| `PostResponseDto` | `id`, `titulo`, `contenido`, `imagenUrl` |
| `AuthResponseDto` | `mensaje`, `usuario`, `accessToken`, `tipoToken`, `expiraEnSegundos` |
| `CarritoResponseDto` | `id`, `usuarioId`, `items[]`, `cantidadTotal`, `subtotal` |
| `ItemCarritoResponseDto` | Producto, variante, nombre, imagen, talla, color, precio, cantidad, subtotal |
| `CambioDevolucionResponseDto` | Identificadores, tipo, estado, motivo y fecha |
| `ErrorResponseDto` | Formato común de errores |

## 4. Ejemplos

**Agregar al carrito**

```json
{"varianteId":101,"cantidad":2}
```

**Respuesta paginada de productos**

```json
{"productos":[],"pagina":1,"limite":12,"total":0}
```

**Crear solicitud de devolución**

```json
{"pedidoItemId":501,"tipo":"devolucion","motivo":"Talla incorrecta","metodoEntrega":"retiro_domicilio"}
```

Los ejemplos no representan registros comprobados de una base particular.

## 5. Reglas importantes

- Los identificadores de ruta son enteros positivos y se verifican mediante pipes.
- Los campos desconocidos o filtros inválidos pueden generar HTTP 400.
- `precioMin` no puede superar `precioMax`.
- La cantidad debe ser un entero positivo.
- La variante del carrito es distinta del producto favorito.
- Las contraseñas no se incluyen en DTO de respuesta.
- Las operaciones de negocio revalidan datos, autorización y stock; no basta la validación del Frontend.
- Los DTO públicos no son un reflejo directo de entidades TypeORM.

## 6. Referencias

- [DTOs en el código](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop/src/dto)
- [FiltrarProductosDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/filtrar-productos.dto.ts)
- [ProductoDetalleResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/producto-detalle-response.dto.ts)
- [AuthResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/auth-response.dto.ts)
