# Controllers y Services — StyleNow Backend 0.3.0

## 1. Regla de diseño

Los **Controllers** reciben solicitudes HTTP y delegan; los **Services** implementan reglas de negocio y coordinan contratos de repositorio. Los adaptadores TypeORM realizan la persistencia en MySQL. Ninguna página visual necesita necesariamente su propio controller.

```text
Ruta HTTP → Controller → Service → Repository (puerto) → TypeORM → MySQL
```

## 2. Controladores y su responsabilidad

| Controller | Recurso o función | Service principal |
|---|---|---|
| `ProductosController` | Catálogo, filtros y detalle | `ProductosService` |
| `CategoriasController` | Categorías y destacadas | `CategoriasService` |
| `ColeccionesController` | Colecciones editoriales | `ColeccionesService` |
| `ComunidadController` | Posts de solo lectura | `ComunidadService` |
| `AuthController` | Registro, login, logout | `AuthService` |
| `UsuariosController` | Perfil y contraseña | `UsuariosService` |
| `CarritoController` | Carrito por usuario | `CarritoService` |
| `FavoritosController` | Listar y guardar favoritos | `FavoritosService` |
| `LooksController` | Consultar, crear, guardar looks | `LooksService` |
| `PedidosController` | Crear y consultar pedidos | `PedidosService` |
| `DireccionesController` | Direcciones del usuario | Servicio de direcciones |
| `AlertasController` | Alertas de precio y reposición | `AlertasService` |
| `CambiosDevolucionesController` | Solicitudes y eventos de posventa | `CambiosDevolucionesService` |
| `LogisticaController` | Seguimiento, envíos y cancelación | `LogisticaService` |

El módulo de imágenes agrega su propio controlador administrativo y público dentro de `src/imagenes/`.

## 3. Responsabilidades especiales

### Productos

`GET /productos` utiliza `FiltrarProductosDto` y devuelve una lista paginada. `GET /productos/:id` valida el identificador y recupera el detalle. El controlador es público; no hay `BusquedaController`, `PdpController` ni `HomeController`.

### Autenticación

Registro y login son públicos. Las contraseñas se derivan mediante scrypt. Login genera JWT Bearer. Logout informa al cliente que cierre la sesión, pero no revoca el token.

### Carrito

Trabaja con `varianteId`, suma cantidades al agregar y revalida stock. Devuelve `CarritoResponseDto` con `cantidadTotal` y `subtotal`.

### Pedidos

La creación convierte el carrito en pedido, copia precios históricos, descuenta inventario y vacía el carrito bajo una transacción SQL.

### Posventa

La solicitud valida propiedad del pedido, pertenencia del ítem y compatibilidad de variante solicitada. Todavía no se ejecutan reembolsos automáticos.

### Comunidad

Únicamente existe `GET /posts`. No se han implementado comentarios ni likes.

## 4. Contratos y pruebas

Los puertos de repositorio separan dominio de TypeORM. En Hito 3, los puertos operativos tienen binding SQL. Las suites unitarias ejercitan servicios; las E2E verifican rutas HTTP y el comportamiento sobre MySQL desechable.

## 5. Ubicación en código

- `src/controllers/`: controladores de negocio.
- `src/services/`: reglas y mapeos de respuesta.
- `src/dto/`: validación y contratos HTTP.
- `src/repositorios/`: puertos de persistencia.
- `src/persistencia/`: infraestructura SQL y TypeORM.
- `src/seguridad/`: autenticación y autorización.
- `src/imagenes/`: imágenes y archivos.
- `src/modulos/`: ensamblaje por dominio.

## Referencias

- [AppModule](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/app.module.ts)
- [CarritoController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)
- [PedidosController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/pedidos.controller.ts)
- [CambiosDevolucionesController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/cambios-devoluciones.controller.ts)
