<html>
<body>
<!--StartFragment--><h1><span>Especificación del Producto — StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Producto:</span></strong><span> Plataforma ecommerce de moda</span><br><strong><span>Versión Backend de referencia:</span></strong><span> 0.3.0</span><br><strong><span>Hito:</span></strong><span> Hito 3</span><br><strong><span>Framework:</span></strong><span> NestJS 11 / TypeScript</span><br><strong><span>Persistencia:</span></strong><span> TypeORM / MySQL 8.4</span><br><strong><span>Comunicación:</span></strong><span> API REST / JSON</span><br><strong><span>Autenticación:</span></strong><span> JWT Bearer</span><br><strong><span>Documentación:</span></strong><span> OpenAPI / Swagger</span><br><strong><span>Repositorio:</span></strong><span> </span><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>grupo-1-backend</span></a></p><div><hr></div><h2><span>1. Identificación del producto</span></h2><p><span>StyleNow es una plataforma ecommerce orientada a la exploración, selección y compra de productos de moda.</span></p><p><span>El sistema permite consultar productos, navegar por categorías, buscar artículos, aplicar filtros, revisar fichas de productos y gestionar funcionalidades asociadas al proceso de compra.</span></p><p><span>El Backend proporciona servicios REST reutilizables que pueden ser consumidos por aplicaciones web y otros clientes compatibles.</span></p><h3><span>Tecnologías principales</span></h3>
Componente | Tecnología
-- | --
Lenguaje | TypeScript
Framework Backend | NestJS 11
Base de datos | MySQL 8.4
ORM | TypeORM
API | REST / JSON
Autenticación | JWT Bearer
Documentación | Swagger / OpenAPI
Contenedores | Docker
Pruebas | Unitarias, integración y E2E

<h3><span>Ejemplo</span></h3><pre><code><span>GET /productos?categoria=mujer&amp;color=negro&amp;talla=M&amp;pagina=1&amp;limite=12</span></code></pre><h3><span>Respuesta</span></h3><p><code><span>ProductosPaginadosResponseDto</span></code></p><p><span>Contiene:</span></p><pre><code><span>productos[]
pagina
limite
total</span></code></pre><p><span>La paginación predeterminada utiliza 12 productos por página y admite un máximo de 50.</span></p><p><span>El catálogo permite combinar filtros sin necesidad de crear endpoints específicos para cada pantalla.</span></p><h2><span>9. Ficha de producto</span></h2><p><span>La ficha presenta información detallada de un artículo.</span></p><h3><span>Endpoint</span></h3><pre><code><span>GET /productos/:id</span></code></pre><p><span>Incluye:</span></p><ul><li><p><span>Nombre.</span></p></li><li><p><span>Precio.</span></p></li><li><p><span>Descripción.</span></p></li><li><p><span>Imagen principal.</span></p></li><li><p><span>Galería.</span></p></li><li><p><span>Calificación.</span></p></li><li><p><span>Colores.</span></p></li><li><p><span>Tallas.</span></p></li><li><p><span>Guía de tallas.</span></p></li><li><p><span>Variantes.</span></p></li><li><p><span>Disponibilidad de stock.</span></p></li></ul><h3><span>Respuesta</span></h3><p><code><span>ProductoDetalleResponseDto</span></code></p><p><span>Las variantes permiten identificar combinaciones específicas de color y talla.</span></p><p><span>Este identificador se utiliza posteriormente en el carrito.</span></p><h2><span>10. Categorías</span></h2><p><span>Las categorías organizan el catálogo de acuerdo con su clasificación comercial.</span></p><h3><span>Endpoints</span></h3><pre><code><span>GET /categorias
GET /categorias?destacada=true</span></code></pre><p><span>Cada categoría dispone de:</span></p><pre><code><span>id
nombre
slug
imagenUrl
destacada</span></code></pre><p><span>El Frontend utiliza el slug para consultar productos:</span></p><pre><code><span>GET /productos?categoria=mujer</span></code></pre><p><span>Ofertas y novedades pueden mostrarse mediante filtros del catálogo sin necesitar categorías independientes.</span></p><h2><span>11. Colecciones editoriales</span></h2><p><span>Las colecciones presentan contenido visual e inspiración.</span></p><h3><span>Endpoint</span></h3><pre><code><span>GET /colecciones</span></code></pre><h3><span>Respuesta</span></h3><p><code><span>ColeccionResponseDto[]</span></code></p><p><span>Cada colección incluye:</span></p><pre><code><span>id
nombre
descripcion
imagenUrl</span></code></pre><p><span>Las colecciones editoriales son distintas de los looks comerciales que agrupan productos y variantes.</span></p><h2><span>12. Búsqueda y filtrado</span></h2><p><span>La búsqueda reutiliza el recurso de productos.</span></p><pre><code><span>GET /productos?search=vestido</span></code></pre><p><span>También permite combinar criterios:</span></p><pre><code><span>GET /productos?search=vestido&amp;color=negro&amp;precioMax=50000</span></code></pre><p><span>Esta decisión reduce duplicación de servicios y facilita la integración con el buscador del Frontend.</span></p><h2><span>13. Registro de usuarios</span></h2><h3><span>Endpoint</span></h3><pre><code><span>POST /auth/registro</span></code></pre><h3><span>DTO de entrada</span></h3><p><code><span>RegistrarUsuarioDto</span></code></p><p><span>El registro crea:</span></p><ul><li><p><span>Usuario.</span></p></li><li><p><span>Credencial protegida mediante hash.</span></p></li><li><p><span>Carrito inicial.</span></p></li></ul><p><span>La creación se coordina mediante una transacción SQL.</span></p><p><span>Las contraseñas se derivan utilizando </span><strong><span>scrypt con sal aleatoria</span></strong><span>.</span></p><p><span>No se almacenan contraseñas en texto plano.</span></p><p><span>Un correo electrónico duplicado genera un conflicto HTTP 409.</span></p><h2><span>14. Inicio de sesión</span></h2><h3><span>Endpoint</span></h3><pre><code><span>POST /auth/login</span></code></pre><h3><span>DTO de entrada</span></h3><p><code><span>LoginDto</span></code></p><p><span>El sistema verifica el correo electrónico y la contraseña.</span></p><h3><span>Respuesta</span></h3><p><code><span>AuthResponseDto</span></code></p><p><span>Incluye:</span></p><pre><code><span>mensaje
usuario
accessToken
tipoToken
expiraEnSegundos</span></code></pre><p><span>El JWT utiliza el esquema Bearer.</span></p><p><span>Ejemplo de uso:</span></p><pre><code><span>Authorization: Bearer {accessToken}</span></code></pre><p><span>La versión actual no implementa refresh tokens ni recuperación automática de contraseña.</span></p><h2><span>15. Cierre de sesión</span></h2><h3><span>Endpoint</span></h3><pre><code><span>POST /auth/logout</span></code></pre><p><span>El servicio confirma la operación de cierre de sesión.</span></p><p><span>El Frontend debe descartar el token y los datos de sesión.</span></p><p><strong><span>Limitación:</span></strong><span> el endpoint no revoca el JWT en el servidor. Un token copiado previamente puede continuar siendo válido hasta su expiración.</span></p><h2><span>16. Mi Cuenta</span></h2><p><span>Los usuarios autenticados pueden consultar y modificar información personal.</span></p><h3><span>Endpoints principales</span></h3><pre><code><span>GET /usuarios/:usuarioId
PATCH /usuarios/:usuarioId
PATCH /usuarios/:usuarioId/contrasena</span></code></pre><p><span>El módulo permite:</span></p><ul><li><p><span>Consultar el perfil.</span></p></li><li><p><span>Actualizar datos personales permitidos.</span></p></li><li><p><span>Cambiar la contraseña verificando la actual.</span></p></li></ul><p><span>Las operaciones se encuentran protegidas mediante autenticación y autorización.</span></p><p><span>Las direcciones del usuario se gestionan desde su módulo correspondiente.</span></p><h2><span>17. Carrito de compras</span></h2><p><span>El carrito administra variantes seleccionadas antes del checkout.</span></p><h3><span>Endpoints</span></h3><pre><code><span>GET    /usuarios/:usuarioId/carrito
POST   /usuarios/:usuarioId/carrito/items
PATCH  /usuarios/:usuarioId/carrito/items/:varianteId
DELETE /usuarios/:usuarioId/carrito/items/:varianteId</span></code></pre><h3><span>Funcionalidades</span></h3><ul><li><p><span>Consultar carrito.</span></p></li><li><p><span>Agregar variantes.</span></p></li><li><p><span>Actualizar cantidades.</span></p></li><li><p><span>Eliminar líneas.</span></p></li><li><p><span>Calcular subtotal.</span></p></li><li><p><span>Consultar cantidad total de unidades.</span></p></li><li><p><span>Validar stock disponible.</span></p></li></ul><p><span>La respuesta </span><code><span>CarritoResponseDto</span></code><span> contiene:</span></p><pre><code><span>id
usuarioId
items[]
cantidadTotal
subtotal</span></code></pre><p><span>El carrito no reserva ni descuenta inventario al agregar productos.</span></p><p><span>El descuento se realiza al confirmar el pedido.</span></p><h2><span>18. Favoritos</span></h2><p><span>Los usuarios pueden consultar y guardar productos favoritos.</span></p><h3><span>Endpoints</span></h3><pre><code><span>GET  /usuarios/:usuarioId/favoritos
POST /usuarios/:usuarioId/favoritos</span></code></pre><p><span>El Backend evita que un mismo producto se agregue repetidamente a los favoritos de un usuario.</span></p><p><span>El contrato vigente no incluye una operación DELETE para eliminar favoritos.</span></p><h2><span>19. Looks</span></h2><p><span>Los looks permiten explorar composiciones formadas por productos y variantes.</span></p><h3><span>Endpoints</span></h3><pre><code><span>GET  /looks
GET  /looks/:lookId
POST /looks
POST /usuarios/:usuarioId/looks</span></code></pre><p><span>El sistema permite:</span></p><ul><li><p><span>Explorar looks públicos.</span></p></li><li><p><span>Consultar su detalle.</span></p></li><li><p><span>Crear combinaciones.</span></p></li><li><p><span>Calcular el precio total.</span></p></li><li><p><span>Guardar looks existentes en una cuenta.</span></p></li></ul><p><span>La creación de looks requiere autenticación.</span></p><p><span>Los looks no equivalen a publicaciones de Comunidad.</span></p><h2><span>20. Pedidos y checkout</span></h2><p><span>El módulo de pedidos administra el proceso de confirmación de compra.</span></p><h3><span>Endpoints</span></h3><pre><code><span>POST /pedidos
GET  /usuarios/:usuarioId/pedidos
GET  /usuarios/:usuarioId/pedidos/:pedidoId</span></code></pre><h3><span>Flujo</span></h3><pre><code><span>Carrito
   |
   v
Checkout
   |
   v
Validación de stock
   |
   v
Transacción MySQL
   |
   +-- Crear pedido
   |
   +-- Registrar ítems
   |
   +-- Descontar stock
   |
   +-- Vaciar carrito
   |
   v
Pedido confirmado</span></code></pre><p><span>La operación registra los precios vigentes y los datos del checkout como referencia histórica.</span></p><p><span>El proceso utiliza transacciones SQL y mecanismos de control de reintentos.</span></p><p><strong><span>Limitación:</span></strong><span> el sistema registra el método de pago, pero no realiza cobros reales mediante una pasarela externa.</span></p><p><span>El costo de envío comercial es cero en el contrato vigente.</span></p><h2><span>21. Direcciones</span></h2><p><span>Los usuarios autenticados pueden gestionar direcciones asociadas a sus cuentas.</span></p><p><span>El checkout admite seleccionar una dirección existente mediante </span><code><span>direccionId</span></code><span>, además de conservar el contrato de dirección de despacho.</span></p><p><span>Las direcciones se encuentran protegidas mediante las reglas de propiedad correspondientes al usuario.</span></p><h2><span>22. Alertas</span></h2><p><span>El módulo permite registrar intereses relacionados con productos.</span></p><h3><span>Endpoints principales</span></h3><pre><code><span>GET    /usuarios/:usuarioId/alertas
POST   /usuarios/:usuarioId/alertas/precio
POST   /usuarios/:usuarioId/alertas/reposicion
DELETE /usuarios/:usuarioId/alertas/:alertaId</span></code></pre><h3><span>Tipos</span></h3><p><strong><span>Alerta de precio</span></strong></p><p><span>Registra un interés en una reducción de precio.</span></p><p><strong><span>Alerta de reposición</span></strong></p><p><span>Registra un interés en el retorno de stock de un producto o variante.</span></p><p><strong><span>Limitación:</span></strong><span> el sistema guarda y administra las alertas, pero todavía no envía notificaciones automáticas.</span></p><h2><span>23. Cambios y devoluciones</span></h2><p><span>El módulo permite registrar solicitudes sobre ítems efectivamente comprados.</span></p><h3><span>Endpoints</span></h3><pre><code><span>POST /usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones
GET  /usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones
GET  /usuarios/:usuarioId/cambios-devoluciones/:solicitudId
GET  /usuarios/:usuarioId/cambios-devoluciones/:solicitudId/eventos</span></code></pre><h3><span>Funcionalidades</span></h3><ul><li><p><span>Solicitar cambios.</span></p></li><li><p><span>Solicitar devoluciones.</span></p></li><li><p><span>Validar propiedad del pedido.</span></p></li><li><p><span>Validar ítems adquiridos.</span></p></li><li><p><span>Verificar variantes de reemplazo.</span></p></li><li><p><span>Consultar solicitudes.</span></p></li><li><p><span>Consultar historial.</span></p></li></ul><p><span>Las solicitudes se crean inicialmente en estado </span><code><span>solicitada</span></code><span>.</span></p><p><span>No se ejecutan reembolsos automáticos ni restituciones de inventario por el simple registro de una solicitud.</span></p><h2><span>24. Logística y seguimiento</span></h2><p><span>El Backend incorpora operaciones de seguimiento y gestión logística.</span></p><h3><span>Endpoints</span></h3><pre><code><span>GET   /usuarios/:usuarioId/pedidos/:pedidoId/seguimiento
POST  /usuarios/:usuarioId/pedidos/:pedidoId/cancelacion
POST  /operaciones/pedidos/:pedidoId/envio
PATCH /operaciones/pedidos/:pedidoId/envio</span></code></pre><p><span>Las operaciones de gestión de envíos requieren autorizaciones adicionales.</span></p><p><span>La cancelación comercial y la restitución de inventario aplican las restricciones del flujo implementado.</span></p><p><span>La disponibilidad de estos endpoints no implica integración con transportistas externos ni despacho físico automático.</span></p><h2><span>25. Comunidad</span></h2><p><span>La sección Comunidad presenta contenido editorial.</span></p><h3><span>Endpoint</span></h3><pre><code><span>GET /posts</span></code></pre><h3><span>Respuesta</span></h3><p><code><span>PostResponseDto[]</span></code></p><p><span>Cada publicación incluye:</span></p><pre><code><span>id
titulo
contenido
imagenUrl</span></code></pre><p><span>El recurso es público y de solo lectura.</span></p><p><span>La API vigente no incluye endpoints para crear publicaciones, comentar o registrar likes.</span></p><h2><span>26. Gestión de imágenes</span></h2><p><span>La versión 0.3.0 incorpora carga y publicación de imágenes de productos.</span></p><h3><span>Carga administrativa</span></h3><pre><code><span>POST /administracion/productos/:productoId/imagenes</span></code></pre><p><span>La solicitud utiliza </span><code><span>multipart/form-data</span></code><span>, con el campo:</span></p><pre><code><span>imagen</span></code></pre><h3><span>Consulta pública</span></h3><pre><code><span>GET /imagenes/productos/:archivo</span></code></pre><h3><span>Validaciones</span></h3><ul><li><p><span>JPEG, PNG o WebP estático.</span></p></li><li><p><span>Tamaño máximo de 5 MiB.</span></p></li><li><p><span>Máximo de 16 millones de píxeles.</span></p></li><li><p><span>Verificación del contenido real.</span></p></li><li><p><span>Nombres de archivo generados por el servidor.</span></p></li><li><p><span>Asociación persistente con el producto.</span></p></li></ul><p><span>La carga administrativa requiere el permiso </span><code><span>productos.imagenes.gestionar</span></code><span>.</span></p><p><span>Los archivos necesitan almacenamiento persistente y respaldo independiente de la base de datos.</span></p><h2><span>27. Principales dominios Backend</span></h2><p><span>La estructura funcional comprende:</span></p><pre><code><span>Productos
Categorías
Colecciones
Autenticación
Usuarios
Direcciones
Carrito
Favoritos
Looks
Pedidos
Alertas
Cambios y devoluciones
Logística
Comunidad
Imágenes</span></code></pre><p><span>Los controladores y servicios se organizan de acuerdo con estas responsabilidades.</span></p><p><span>La cantidad de controladores no representa necesariamente la cantidad total de operaciones HTTP disponibles.</span></p><h2><span>28. DTO y validaciones</span></h2><p><span>Los DTO establecen los contratos de entrada y salida.</span></p><h3><span>Ejemplos de entrada</span></h3><pre><code><span>FiltrarProductosDto
FiltrarCategoriasDto
RegistrarUsuarioDto
LoginDto
ActualizarUsuarioDto
AgregarItemCarritoDto
ActualizarCantidadDto
AgregarFavoritoDto
CrearLookDto
CrearPedidoDto
CrearCambioDevolucionDto</span></code></pre><h3><span>Ejemplos de salida</span></h3><pre><code><span>ProductosPaginadosResponseDto
ProductoResponseDto
ProductoDetalleResponseDto
VarianteResponseDto
CategoriaResponseDto
ColeccionResponseDto
AuthResponseDto
UsuarioResponseDto
CarritoResponseDto
ItemCarritoResponseDto
PedidoResponseDto
PedidoDetalleResponseDto
LookResponseDto
PostResponseDto
CambioDevolucionResponseDto
ErrorResponseDto</span></code></pre><p><span>La aplicación utiliza validaciones de entrada, pipes, guards y manejo estructurado de errores.</span></p><p><span>Los servicios no deben confiar en los precios o totales comerciales enviados por el Frontend.</span></p><h2><span>29. Seguridad</span></h2><p><span>La arquitectura incorpora mecanismos de seguridad orientados a proteger operaciones y datos.</span></p><h3><span>Autenticación</span></h3><ul><li><p><span>JWT Bearer.</span></p></li><li><p><span>Verificación de contraseñas mediante scrypt.</span></p></li><li><p><span>Expiración configurable de tokens.</span></p></li></ul><h3><span>Autorización</span></h3><ul><li><p><span>Protección de endpoints privados.</span></p></li><li><p><span>Verificación de propiedad de recursos.</span></p></li><li><p><span>Permisos adicionales para operaciones administrativas.</span></p></li></ul><h3><span>Datos personales</span></h3><p><span>Las respuestas HTTP exponen únicamente los campos definidos por sus DTO.</span></p><p><span>Los registros HTTP evitan almacenar cuerpos de solicitudes y cabeceras sensibles.</span></p><h3><span>Errores</span></h3><p><span>Los errores utilizan una estructura común que incluye:</span></p><pre><code><span>statusCode
message
error
requestId
timestamp
path</span></code></pre><h3><span>Limitaciones conocidas</span></h3><ul><li><p><span>No existe revocación inmediata de JWT mediante logout.</span></p></li><li><p><span>No hay recuperación automática de contraseñas.</span></p></li><li><p><span>No existe rate limiting de registro/login en la versión documentada.</span></p></li><li><p><span>Los permisos administrativos requieren configuración específica.</span></p></li></ul><h2><span>30. Base de datos y persistencia</span></h2><p><span>La aplicación utiliza MySQL mediante TypeORM.</span></p><p><span>La persistencia comprende:</span></p><ul><li><p><span>Usuarios y credenciales.</span></p></li><li><p><span>Productos y variantes.</span></p></li><li><p><span>Categorías y colecciones.</span></p></li><li><p><span>Publicaciones.</span></p></li><li><p><span>Carritos.</span></p></li><li><p><span>Favoritos.</span></p></li><li><p><span>Direcciones.</span></p></li><li><p><span>Pedidos e ítems.</span></p></li><li><p><span>Looks.</span></p></li><li><p><span>Alertas.</span></p></li><li><p><span>Solicitudes de posventa.</span></p></li><li><p><span>Logística.</span></p></li><li><p><span>Metadatos y asociaciones de imágenes.</span></p></li></ul><p><span>Las operaciones de negocio que requieren consistencia utilizan transacciones.</span></p><h3><span>Política de migraciones</span></h3><p><span>La versión mantiene desactivadas las opciones automáticas </span><code><span>synchronize</span></code><span> y </span><code><span>migrationsRun</span></code><span>.</span></p><p><span>Las migraciones deben ejecutarse explícitamente en una base de datos autorizada.</span></p><p><span>La indisponibilidad de MySQL impide iniciar el Backend.</span></p><h2><span>31. Documentación de la API</span></h2><p><span>La documentación se publica mediante Swagger/OpenAPI.</span></p><p><span>En una configuración local predeterminada:</span></p><pre><code><span>http://localhost:3000/api</span></code></pre><p><span>El documento OpenAPI JSON se encuentra en:</span></p><pre><code><span>http://localhost:3000/api-json</span></code></pre><p><span>Las rutas de negocio no utilizan un prefijo global </span><code><span>/api</span></code><span>.</span></p><p><span>Swagger documenta:</span></p><ul><li><p><span>Controladores.</span></p></li><li><p><span>Operaciones HTTP.</span></p></li><li><p><span>Parámetros.</span></p></li><li><p><span>Query Parameters.</span></p></li><li><p><span>Request Body.</span></p></li><li><p><span>DTO.</span></p></li><li><p><span>Respuestas.</span></p></li><li><p><span>Esquemas de autenticación.</span></p></li><li><p><span>Códigos de error.</span></p></li></ul><p><span>Swagger funciona como referencia de integración para el equipo Frontend.</span></p><h2><span>32. Pruebas y calidad</span></h2><p><span>El Backend dispone de validaciones automatizadas que comprenden:</span></p><ul><li><p><span>Compilación TypeScript.</span></p></li><li><p><span>Build NestJS.</span></p></li><li><p><span>ESLint.</span></p></li><li><p><span>Prettier.</span></p></li><li><p><span>Pruebas unitarias.</span></p></li><li><p><span>Pruebas E2E.</span></p></li><li><p><span>Laboratorios de persistencia MySQL.</span></p></li><li><p><span>Verificaciones de configuración y arranque.</span></p></li><li><p><span>Pruebas de transacciones.</span></p></li><li><p><span>Validaciones de autenticación y autorización.</span></p></li></ul><p><span>La documentación de entrega y los resultados de regresión constituyen las referencias para verificar el alcance académico certificado.</span></p><p><span>La existencia de pruebas satisfactorias no reemplaza la validación del entorno real de despliegue.</span></p><h2><span>33. Decisiones técnicas principales</span></h2><h3><span>Arquitectura modular</span></h3><p><span>Las funcionalidades se agrupan por dominio, evitando controladores específicos para cada pantalla.</span></p><h3><span>Reutilización de endpoints</span></h3><p><span>Un endpoint puede servir diferentes necesidades mediante parámetros.</span></p><p><span>Ejemplo:</span></p><pre><code><span>GET /productos
GET /productos?oferta=true
GET /productos?novedad=true</span></code></pre><h3><span>Persistencia SQL obligatoria</span></h3><p><span>MySQL constituye la fuente operativa de datos.</span></p><h3><span>Seguridad por capas</span></h3><p><span>La autenticación identifica al usuario y la autorización comprueba el acceso a los recursos.</span></p><h3><span>Transacciones</span></h3><p><span>Los procesos críticos, como checkout, protegen la consistencia de las operaciones SQL.</span></p><h3><span>Documentación como contrato</span></h3><p><span>Swagger y los DTO mantienen un contrato verificable entre Backend y Frontend.</span></p><h2><span>34. Funcionalidades pendientes o limitadas</span></h2><p><span>La versión 0.3.0 no constituye una plataforma comercial completamente operativa.</span></p><p><span>Entre las capacidades pendientes se encuentran:</span></p><ul><li><p><span>Integración con pasarelas de pago reales.</span></p></li><li><p><span>Reembolsos automáticos.</span></p></li><li><p><span>Procesamiento completo de cambios físicos.</span></p></li><li><p><span>Notificaciones automáticas de alertas.</span></p></li><li><p><span>Recuperación de contraseñas.</span></p></li><li><p><span>Revocación inmediata de JWT.</span></p></li><li><p><span>Funcionalidades sociales de comentarios y likes.</span></p></li><li><p><span>Edición y eliminación pública de publicaciones.</span></p></li><li><p><span>Eliminación de favoritos mediante API.</span></p></li><li><p><span>Endpoint independiente para vaciar el carrito.</span></p></li><li><p><span>Integración comercial completa con transportistas.</span></p></li><li><p><span>Revisión definitiva de algunas decisiones de normalización y catálogos comerciales.</span></p></li></ul><p><span>Estas limitaciones deben distinguirse de los servicios efectivamente implementados.</span></p><h2><span>35. Despliegue y operación</span></h2><p><span>La aplicación puede ejecutarse en un entorno configurado con Node.js, MySQL y los secretos requeridos.</span></p><p><span>También dispone de configuración de contenedores Docker.</span></p><h3><span>Variables principales</span></h3><pre><code><span>PORT
APP_NAME
APP_VERSION
JWT_SECRET
JWT_EXPIRACION_SEGUNDOS
DB_HOST
DB_PORT
DB_USERNAME
DB_PASSWORD
DB_DATABASE
CORS_ORIGENES
IMAGENES_DIRECTORIO</span></code></pre><p><span>El arranque debe validar la configuración obligatoria.</span></p><p><span>Los secretos no deben almacenarse en el repositorio.</span></p><p><span>La versión publicada en Swagger debe corresponder al artefacto desplegado y verificarse en cada entorno.</span></p><h2><span>36. Resultado del Hito 3</span></h2><p><span>La versión 0.3.0 constituye una evolución sustancial frente al contrato inicial de Hito 1.</span></p><p><span>El proyecto dispone de:</span></p><ul><li><p><span>API REST con NestJS.</span></p></li><li><p><span>Arquitectura organizada por dominios.</span></p></li><li><p><span>DTO y validaciones.</span></p></li><li><p><span>Persistencia MySQL mediante TypeORM.</span></p></li><li><p><span>Autenticación JWT.</span></p></li><li><p><span>Protección de recursos privados.</span></p></li><li><p><span>Checkout transaccional.</span></p></li><li><p><span>Catálogo y variantes.</span></p></li><li><p><span>Gestión de usuarios.</span></p></li><li><p><span>Carrito, favoritos y pedidos.</span></p></li><li><p><span>Looks y alertas.</span></p></li><li><p><span>Solicitudes de cambios y devoluciones.</span></p></li><li><p><span>Operaciones logísticas.</span></p></li><li><p><span>Gestión de imágenes.</span></p></li><li><p><span>Documentación Swagger.</span></p></li><li><p><span>Pruebas automatizadas y documentación técnica.</span></p></li></ul><p><span>El cierre académico requiere conservar las evidencias y completar los entregables exigidos por el curso.</span></p><h2><span>37. Referencias</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md"><span>README técnico</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md"><span>MER físico Hito 3</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md"><span>Documentación de entrega Hito 3</span></a></p></li></ul><h3><span>Referencia histórica — Hito 1</span></h3><p><span>La especificación original corresponde a la fase inicial del proyecto.</span></p><p><strong><span>Tag histórico:</span></strong><span> </span><code><span>hito-1</span></code><br><strong><span>Commit histórico:</span></strong><span> </span><code><span>f787a1cde3f4aa2faaa26809bffa740ddd4be105</span></code></p><p><span>La información del Hito 1 se conserva como antecedente de evolución y no debe interpretarse como descripción de la arquitectura operativa 0.3.0.</span></p><div><hr></div><p><strong><span>Desarrollado por Grupo 1 — StyleNow</span></strong><br><strong><span>Documento de referencia: Especificación del Producto, Hito 3 — Backend 0.3.0.</span></strong></p><!--EndFragment-->
</body>
</html># Especificación del Producto — StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Producto:** Plataforma ecommerce de moda  
**Versión Backend de referencia:** 0.3.0  
**Hito:** Hito 3  
**Framework:** NestJS 11 / TypeScript  
**Persistencia:** TypeORM / MySQL 8.4  
**Comunicación:** API REST / JSON  
**Autenticación:** JWT Bearer  
**Documentación:** OpenAPI / Swagger  
**Repositorio:** [[grupo-1-backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)

---

## 1. Identificación del producto

StyleNow es una plataforma ecommerce orientada a la exploración, selección y compra de productos de moda.

El sistema permite consultar productos, navegar por categorías, buscar artículos, aplicar filtros, revisar fichas de productos y gestionar funcionalidades asociadas al proceso de compra.

El Backend proporciona servicios REST reutilizables que pueden ser consumidos por aplicaciones web y otros clientes compatibles.

### Tecnologías principales

| Componente | Tecnología |
|---|---|
| Lenguaje | TypeScript |
| Framework Backend | NestJS 11 |
| Base de datos | MySQL 8.4 |
| ORM | TypeORM |
| API | REST / JSON |
| Autenticación | JWT Bearer |
| Documentación | Swagger / OpenAPI |
| Contenedores | Docker |
| Pruebas | Unitarias, integración y E2E |

La versión 0.3.0 utiliza persistencia SQL obligatoria. No dispone de un mecanismo operativo de respaldo mediante repositorios dummy.

## 2. Descripción general

StyleNow permite a los usuarios descubrir productos y realizar operaciones propias de una plataforma de comercio electrónico.

Las principales áreas funcionales son:

- Home.
- Productos y catálogo.
- Categorías.
- Colecciones editoriales.
- Búsqueda y filtros.
- Ficha de producto.
- Registro e inicio de sesión.
- Mi Cuenta.
- Carrito de compras.
- Favoritos.
- Looks.
- Pedidos y checkout.
- Direcciones.
- Alertas.
- Cambios y devoluciones.
- Seguimiento logístico.
- Comunidad.
- Ayuda y contenido informativo.

Las funcionalidades se organizan por dominios de negocio y no mediante un controlador independiente por cada pantalla del Frontend.

## 3. Objetivo del producto

El objetivo principal de StyleNow es proporcionar una experiencia digital de compra de moda mediante servicios seguros, documentados y reutilizables.

El usuario puede:

1. Explorar productos.
2. Consultar novedades y ofertas.
3. Navegar por categorías.
4. Buscar y filtrar productos.
5. Revisar información detallada.
6. Seleccionar variantes de talla y color.
7. Administrar un carrito de compras.
8. Guardar productos favoritos.
9. Registrarse e iniciar sesión.
10. Gestionar su perfil y direcciones.
11. Crear y consultar pedidos.
12. Explorar y crear looks.
13. Registrar alertas de productos.
14. Solicitar cambios o devoluciones.
15. Consultar información de seguimiento.
16. Explorar publicaciones editoriales.

El Backend implementa las operaciones correspondientes según el alcance actual de cada módulo.

## 4. Evolución del proyecto

### Hito 1 — Contratos iniciales

Se establecieron las bases técnicas del proyecto:

- Estructura NestJS.
- Controladores y servicios.
- Identificación de dominios.
- DTO de entrada y salida.
- Contratos HTTP.
- Documentación Swagger.
- Datos simulados en memoria.
- Flujo de trabajo Git.

La implementación inicial priorizaba la definición de contratos sobre la persistencia definitiva.

### Hito 2 — Evolución de arquitectura

El proyecto avanzó hacia la organización de servicios, validaciones, responsabilidades de dominio y preparación de la persistencia.

### Hito 3 — Persistencia e integración

La versión 0.3.0 incorpora:

- Persistencia MySQL obligatoria.
- Repositorios y adaptadores TypeORM.
- Autenticación JWT.
- Contraseñas almacenadas mediante hash scrypt.
- Controles de autorización.
- Operaciones transaccionales.
- Checkout con control de stock.
- Gestión de imágenes de productos.
- Servicios de logística.
- Validaciones de entrada.
- Manejo estructurado de errores.
- Pruebas automatizadas y laboratorios SQL.

La evolución técnica no implica que todas las funcionalidades comerciales estén completamente automatizadas.

## 5. Usuarios del sistema

### 5.1. Visitante

Usuario que accede sin autenticarse.

Puede:

- Consultar productos.
- Navegar por categorías.
- Consultar colecciones.
- Buscar y aplicar filtros.
- Abrir fichas de productos.
- Consultar looks públicos.
- Visualizar publicaciones de Comunidad.

### 5.2. Usuario registrado

Usuario autenticado mediante JWT.

Además de las funcionalidades públicas, puede:

- Consultar y modificar su perfil.
- Cambiar su contraseña.
- Gestionar direcciones.
- Consultar y modificar su carrito.
- Guardar favoritos.
- Crear y consultar pedidos.
- Crear y guardar looks.
- Registrar alertas.
- Solicitar cambios y devoluciones.
- Consultar seguimiento de sus pedidos.

Las operaciones privadas requieren autenticación y autorización sobre los recursos correspondientes.

### 5.3. Operadores autorizados

Determinadas operaciones administrativas requieren permisos adicionales.

Ejemplos:

- Gestión de imágenes de productos.
- Operaciones logísticas.

Un JWT válido no otorga automáticamente permisos administrativos.

## 6. Arquitectura del sistema

La arquitectura vigente separa la capa HTTP, la lógica de negocio y la persistencia.

```text
Frontend React
      |
      | HTTP REST / JSON
      v
NestJS Controllers
      |
      v
DTO + Pipes + Guards
      |
      v
Services
      |
      v
Contratos de repositorio
      |
      v
Adaptadores TypeORM
      |
      v
MySQL 8.4
```

### Responsabilidades

**Controllers**

Exponen operaciones HTTP, reciben parámetros y delegan la ejecución.

**DTO**

Definen y validan las estructuras de entrada y salida.

**Services**

Implementan reglas de negocio y coordinan procesos.

**Repositorios**

Definen los contratos de acceso a datos.

**Adaptadores TypeORM**

Implementan las operaciones persistentes mediante MySQL.

**Guards y autorización**

Protegen recursos privados y verifican la identidad o capacidades necesarias.

### Persistencia obligatoria

La versión 0.3.0 necesita una configuración MySQL válida para iniciar.

Si la conexión SQL no está disponible, la aplicación falla durante el arranque.

No cambia automáticamente a persistencia en memoria.

## 7. Home

Home presenta el contenido principal del ecommerce.

Incluye:

- Catálogo.
- Nueva colección.
- Ofertas.
- Categorías destacadas.
- Inspiración.
- Buscador.
- Acceso a autenticación.
- Acceso al carrito.

### Endpoints principales

```http
GET /productos
GET /productos?novedad=true
GET /productos?oferta=true
GET /categorias?destacada=true
GET /colecciones
```

Estos servicios son públicos.

No se implementa un `HomeController` independiente.

## 8. Catálogo de productos

El catálogo permite consultar productos mediante distintos criterios.

### Endpoint

```http
GET /productos
```

### Filtros admitidos

| Parámetro | Función |
|---|---|
| `search` | Búsqueda por texto. |
| `categoria` | Slug de categoría. |
| `talla` | Talla disponible. |
| `color` | Color disponible. |
| `precioMin` | Precio mínimo. |
| `precioMax` | Precio máximo. |
| `novedad` | Productos de nueva colección. |
| `oferta` | Productos en oferta. |
| `orden` | Ordenamiento. |
| `pagina` | Número de página. |
| `limite` | Elementos por página. |

### Ejemplo

```http
GET /productos?categoria=mujer&color=negro&talla=M&pagina=1&limite=12
```

### Respuesta

`ProductosPaginadosResponseDto`

Contiene:

```text
productos[]
pagina
limite
total
```

La paginación predeterminada utiliza 12 productos por página y admite un máximo de 50.

El catálogo permite combinar filtros sin necesidad de crear endpoints específicos para cada pantalla.

## 9. Ficha de producto

La ficha presenta información detallada de un artículo.

### Endpoint

```http
GET /productos/:id
```

Incluye:

- Nombre.
- Precio.
- Descripción.
- Imagen principal.
- Galería.
- Calificación.
- Colores.
- Tallas.
- Guía de tallas.
- Variantes.
- Disponibilidad de stock.

### Respuesta

`ProductoDetalleResponseDto`

Las variantes permiten identificar combinaciones específicas de color y talla.

Este identificador se utiliza posteriormente en el carrito.

## 10. Categorías

Las categorías organizan el catálogo de acuerdo con su clasificación comercial.

### Endpoints

```http
GET /categorias
GET /categorias?destacada=true
```

Cada categoría dispone de:

```text
id
nombre
slug
imagenUrl
destacada
```

El Frontend utiliza el slug para consultar productos:

```http
GET /productos?categoria=mujer
```

Ofertas y novedades pueden mostrarse mediante filtros del catálogo sin necesitar categorías independientes.

## 11. Colecciones editoriales

Las colecciones presentan contenido visual e inspiración.

### Endpoint

```http
GET /colecciones
```

### Respuesta

`ColeccionResponseDto[]`

Cada colección incluye:

```text
id
nombre
descripcion
imagenUrl
```

Las colecciones editoriales son distintas de los looks comerciales que agrupan productos y variantes.

## 12. Búsqueda y filtrado

La búsqueda reutiliza el recurso de productos.

```http
GET /productos?search=vestido
```

También permite combinar criterios:

```http
GET /productos?search=vestido&color=negro&precioMax=50000
```

Esta decisión reduce duplicación de servicios y facilita la integración con el buscador del Frontend.

## 13. Registro de usuarios

### Endpoint

```http
POST /auth/registro
```

### DTO de entrada

`RegistrarUsuarioDto`

El registro crea:

- Usuario.
- Credencial protegida mediante hash.
- Carrito inicial.

La creación se coordina mediante una transacción SQL.

Las contraseñas se derivan utilizando **scrypt con sal aleatoria**.

No se almacenan contraseñas en texto plano.

Un correo electrónico duplicado genera un conflicto HTTP 409.

## 14. Inicio de sesión

### Endpoint

```http
POST /auth/login
```

### DTO de entrada

`LoginDto`

El sistema verifica el correo electrónico y la contraseña.

### Respuesta

`AuthResponseDto`

Incluye:

```text
mensaje
usuario
accessToken
tipoToken
expiraEnSegundos
```

El JWT utiliza el esquema Bearer.

Ejemplo de uso:

```http
Authorization: Bearer {accessToken}
```

La versión actual no implementa refresh tokens ni recuperación automática de contraseña.

## 15. Cierre de sesión

### Endpoint

```http
POST /auth/logout
```

El servicio confirma la operación de cierre de sesión.

El Frontend debe descartar el token y los datos de sesión.

**Limitación:** el endpoint no revoca el JWT en el servidor. Un token copiado previamente puede continuar siendo válido hasta su expiración.

## 16. Mi Cuenta

Los usuarios autenticados pueden consultar y modificar información personal.

### Endpoints principales

```http
GET /usuarios/:usuarioId
PATCH /usuarios/:usuarioId
PATCH /usuarios/:usuarioId/contrasena
```

El módulo permite:

- Consultar el perfil.
- Actualizar datos personales permitidos.
- Cambiar la contraseña verificando la actual.

Las operaciones se encuentran protegidas mediante autenticación y autorización.

Las direcciones del usuario se gestionan desde su módulo correspondiente.

## 17. Carrito de compras

El carrito administra variantes seleccionadas antes del checkout.

### Endpoints

```http
GET    /usuarios/:usuarioId/carrito
POST   /usuarios/:usuarioId/carrito/items
PATCH  /usuarios/:usuarioId/carrito/items/:varianteId
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

### Funcionalidades

- Consultar carrito.
- Agregar variantes.
- Actualizar cantidades.
- Eliminar líneas.
- Calcular subtotal.
- Consultar cantidad total de unidades.
- Validar stock disponible.

La respuesta `CarritoResponseDto` contiene:

```text
id
usuarioId
items[]
cantidadTotal
subtotal
```

El carrito no reserva ni descuenta inventario al agregar productos.

El descuento se realiza al confirmar el pedido.

## 18. Favoritos

Los usuarios pueden consultar y guardar productos favoritos.

### Endpoints

```http
GET  /usuarios/:usuarioId/favoritos
POST /usuarios/:usuarioId/favoritos
```

El Backend evita que un mismo producto se agregue repetidamente a los favoritos de un usuario.

El contrato vigente no incluye una operación DELETE para eliminar favoritos.

## 19. Looks

Los looks permiten explorar composiciones formadas por productos y variantes.

### Endpoints

```http
GET  /looks
GET  /looks/:lookId
POST /looks
POST /usuarios/:usuarioId/looks
```

El sistema permite:

- Explorar looks públicos.
- Consultar su detalle.
- Crear combinaciones.
- Calcular el precio total.
- Guardar looks existentes en una cuenta.

La creación de looks requiere autenticación.

Los looks no equivalen a publicaciones de Comunidad.

## 20. Pedidos y checkout

El módulo de pedidos administra el proceso de confirmación de compra.

### Endpoints

```http
POST /pedidos
GET  /usuarios/:usuarioId/pedidos
GET  /usuarios/:usuarioId/pedidos/:pedidoId
```

### Flujo

```text
Carrito
   |
   v
Checkout
   |
   v
Validación de stock
   |
   v
Transacción MySQL
   |
   +-- Crear pedido
   |
   +-- Registrar ítems
   |
   +-- Descontar stock
   |
   +-- Vaciar carrito
   |
   v
Pedido confirmado
```

La operación registra los precios vigentes y los datos del checkout como referencia histórica.

El proceso utiliza transacciones SQL y mecanismos de control de reintentos.

**Limitación:** el sistema registra el método de pago, pero no realiza cobros reales mediante una pasarela externa.

El costo de envío comercial es cero en el contrato vigente.

## 21. Direcciones

Los usuarios autenticados pueden gestionar direcciones asociadas a sus cuentas.

El checkout admite seleccionar una dirección existente mediante `direccionId`, además de conservar el contrato de dirección de despacho.

Las direcciones se encuentran protegidas mediante las reglas de propiedad correspondientes al usuario.

## 22. Alertas

El módulo permite registrar intereses relacionados con productos.

### Endpoints principales

```http
GET    /usuarios/:usuarioId/alertas
POST   /usuarios/:usuarioId/alertas/precio
POST   /usuarios/:usuarioId/alertas/reposicion
DELETE /usuarios/:usuarioId/alertas/:alertaId
```

### Tipos

**Alerta de precio**

Registra un interés en una reducción de precio.

**Alerta de reposición**

Registra un interés en el retorno de stock de un producto o variante.

**Limitación:** el sistema guarda y administra las alertas, pero todavía no envía notificaciones automáticas.

## 23. Cambios y devoluciones

El módulo permite registrar solicitudes sobre ítems efectivamente comprados.

### Endpoints

```http
POST /usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones
GET  /usuarios/:usuarioId/pedidos/:pedidoId/cambios-devoluciones
GET  /usuarios/:usuarioId/cambios-devoluciones/:solicitudId
GET  /usuarios/:usuarioId/cambios-devoluciones/:solicitudId/eventos
```

### Funcionalidades

- Solicitar cambios.
- Solicitar devoluciones.
- Validar propiedad del pedido.
- Validar ítems adquiridos.
- Verificar variantes de reemplazo.
- Consultar solicitudes.
- Consultar historial.

Las solicitudes se crean inicialmente en estado `solicitada`.

No se ejecutan reembolsos automáticos ni restituciones de inventario por el simple registro de una solicitud.

## 24. Logística y seguimiento

El Backend incorpora operaciones de seguimiento y gestión logística.

### Endpoints

```http
GET   /usuarios/:usuarioId/pedidos/:pedidoId/seguimiento
POST  /usuarios/:usuarioId/pedidos/:pedidoId/cancelacion
POST  /operaciones/pedidos/:pedidoId/envio
PATCH /operaciones/pedidos/:pedidoId/envio
```

Las operaciones de gestión de envíos requieren autorizaciones adicionales.

La cancelación comercial y la restitución de inventario aplican las restricciones del flujo implementado.

La disponibilidad de estos endpoints no implica integración con transportistas externos ni despacho físico automático.

## 25. Comunidad

La sección Comunidad presenta contenido editorial.

### Endpoint

```http
GET /posts
```

### Respuesta

`PostResponseDto[]`

Cada publicación incluye:

```text
id
titulo
contenido
imagenUrl
```

El recurso es público y de solo lectura.

La API vigente no incluye endpoints para crear publicaciones, comentar o registrar likes.

## 26. Gestión de imágenes

La versión 0.3.0 incorpora carga y publicación de imágenes de productos.

### Carga administrativa

```http
POST /administracion/productos/:productoId/imagenes
```

La solicitud utiliza `multipart/form-data`, con el campo:

```text
imagen
```

### Consulta pública

```http
GET /imagenes/productos/:archivo
```

### Validaciones

- JPEG, PNG o WebP estático.
- Tamaño máximo de 5 MiB.
- Máximo de 16 millones de píxeles.
- Verificación del contenido real.
- Nombres de archivo generados por el servidor.
- Asociación persistente con el producto.

La carga administrativa requiere el permiso `productos.imagenes.gestionar`.

Los archivos necesitan almacenamiento persistente y respaldo independiente de la base de datos.

## 27. Principales dominios Backend

La estructura funcional comprende:

```text
Productos
Categorías
Colecciones
Autenticación
Usuarios
Direcciones
Carrito
Favoritos
Looks
Pedidos
Alertas
Cambios y devoluciones
Logística
Comunidad
Imágenes
```

Los controladores y servicios se organizan de acuerdo con estas responsabilidades.

La cantidad de controladores no representa necesariamente la cantidad total de operaciones HTTP disponibles.

## 28. DTO y validaciones

Los DTO establecen los contratos de entrada y salida.

### Ejemplos de entrada

```text
FiltrarProductosDto
FiltrarCategoriasDto
RegistrarUsuarioDto
LoginDto
ActualizarUsuarioDto
AgregarItemCarritoDto
ActualizarCantidadDto
AgregarFavoritoDto
CrearLookDto
CrearPedidoDto
CrearCambioDevolucionDto
```

### Ejemplos de salida

```text
ProductosPaginadosResponseDto
ProductoResponseDto
ProductoDetalleResponseDto
VarianteResponseDto
CategoriaResponseDto
ColeccionResponseDto
AuthResponseDto
UsuarioResponseDto
CarritoResponseDto
ItemCarritoResponseDto
PedidoResponseDto
PedidoDetalleResponseDto
LookResponseDto
PostResponseDto
CambioDevolucionResponseDto
ErrorResponseDto
```

La aplicación utiliza validaciones de entrada, pipes, guards y manejo estructurado de errores.

Los servicios no deben confiar en los precios o totales comerciales enviados por el Frontend.

## 29. Seguridad

La arquitectura incorpora mecanismos de seguridad orientados a proteger operaciones y datos.

### Autenticación

- JWT Bearer.
- Verificación de contraseñas mediante scrypt.
- Expiración configurable de tokens.

### Autorización

- Protección de endpoints privados.
- Verificación de propiedad de recursos.
- Permisos adicionales para operaciones administrativas.

### Datos personales

Las respuestas HTTP exponen únicamente los campos definidos por sus DTO.

Los registros HTTP evitan almacenar cuerpos de solicitudes y cabeceras sensibles.

### Errores

Los errores utilizan una estructura común que incluye:

```text
statusCode
message
error
requestId
timestamp
path
```

### Limitaciones conocidas

- No existe revocación inmediata de JWT mediante logout.
- No hay recuperación automática de contraseñas.
- No existe rate limiting de registro/login en la versión documentada.
- Los permisos administrativos requieren configuración específica.

## 30. Base de datos y persistencia

La aplicación utiliza MySQL mediante TypeORM.

La persistencia comprende:

- Usuarios y credenciales.
- Productos y variantes.
- Categorías y colecciones.
- Publicaciones.
- Carritos.
- Favoritos.
- Direcciones.
- Pedidos e ítems.
- Looks.
- Alertas.
- Solicitudes de posventa.
- Logística.
- Metadatos y asociaciones de imágenes.

Las operaciones de negocio que requieren consistencia utilizan transacciones.

### Política de migraciones

La versión mantiene desactivadas las opciones automáticas `synchronize` y `migrationsRun`.

Las migraciones deben ejecutarse explícitamente en una base de datos autorizada.

La indisponibilidad de MySQL impide iniciar el Backend.

## 31. Documentación de la API

La documentación se publica mediante Swagger/OpenAPI.

En una configuración local predeterminada:

```text
http://localhost:3000/api
```

El documento OpenAPI JSON se encuentra en:

```text
http://localhost:3000/api-json
```

Las rutas de negocio no utilizan un prefijo global `/api`.

Swagger documenta:

- Controladores.
- Operaciones HTTP.
- Parámetros.
- Query Parameters.
- Request Body.
- DTO.
- Respuestas.
- Esquemas de autenticación.
- Códigos de error.

Swagger funciona como referencia de integración para el equipo Frontend.

## 32. Pruebas y calidad

El Backend dispone de validaciones automatizadas que comprenden:

- Compilación TypeScript.
- Build NestJS.
- ESLint.
- Prettier.
- Pruebas unitarias.
- Pruebas E2E.
- Laboratorios de persistencia MySQL.
- Verificaciones de configuración y arranque.
- Pruebas de transacciones.
- Validaciones de autenticación y autorización.

La documentación de entrega y los resultados de regresión constituyen las referencias para verificar el alcance académico certificado.

La existencia de pruebas satisfactorias no reemplaza la validación del entorno real de despliegue.

## 33. Decisiones técnicas principales

### Arquitectura modular

Las funcionalidades se agrupan por dominio, evitando controladores específicos para cada pantalla.

### Reutilización de endpoints

Un endpoint puede servir diferentes necesidades mediante parámetros.

Ejemplo:

```http
GET /productos
GET /productos?oferta=true
GET /productos?novedad=true
```

### Persistencia SQL obligatoria

MySQL constituye la fuente operativa de datos.

### Seguridad por capas

La autenticación identifica al usuario y la autorización comprueba el acceso a los recursos.

### Transacciones

Los procesos críticos, como checkout, protegen la consistencia de las operaciones SQL.

### Documentación como contrato

Swagger y los DTO mantienen un contrato verificable entre Backend y Frontend.

## 34. Funcionalidades pendientes o limitadas

La versión 0.3.0 no constituye una plataforma comercial completamente operativa.

Entre las capacidades pendientes se encuentran:

- Integración con pasarelas de pago reales.
- Reembolsos automáticos.
- Procesamiento completo de cambios físicos.
- Notificaciones automáticas de alertas.
- Recuperación de contraseñas.
- Revocación inmediata de JWT.
- Funcionalidades sociales de comentarios y likes.
- Edición y eliminación pública de publicaciones.
- Eliminación de favoritos mediante API.
- Endpoint independiente para vaciar el carrito.
- Integración comercial completa con transportistas.
- Revisión definitiva de algunas decisiones de normalización y catálogos comerciales.

Estas limitaciones deben distinguirse de los servicios efectivamente implementados.

## 35. Despliegue y operación

La aplicación puede ejecutarse en un entorno configurado con Node.js, MySQL y los secretos requeridos.

También dispone de configuración de contenedores Docker.

### Variables principales

```text
PORT
APP_NAME
APP_VERSION
JWT_SECRET
JWT_EXPIRACION_SEGUNDOS
DB_HOST
DB_PORT
DB_USERNAME
DB_PASSWORD
DB_DATABASE
CORS_ORIGENES
IMAGENES_DIRECTORIO
```

El arranque debe validar la configuración obligatoria.

Los secretos no deben almacenarse en el repositorio.

La versión publicada en Swagger debe corresponder al artefacto desplegado y verificarse en cada entorno.

## 36. Resultado del Hito 3

La versión 0.3.0 constituye una evolución sustancial frente al contrato inicial de Hito 1.

El proyecto dispone de:

- API REST con NestJS.
- Arquitectura organizada por dominios.
- DTO y validaciones.
- Persistencia MySQL mediante TypeORM.
- Autenticación JWT.
- Protección de recursos privados.
- Checkout transaccional.
- Catálogo y variantes.
- Gestión de usuarios.
- Carrito, favoritos y pedidos.
- Looks y alertas.
- Solicitudes de cambios y devoluciones.
- Operaciones logísticas.
- Gestión de imágenes.
- Documentación Swagger.
- Pruebas automatizadas y documentación técnica.

El cierre académico requiere conservar las evidencias y completar los entregables exigidos por el curso.

## 37. Referencias

- [[Repositorio Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[README técnico](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
- [[MER físico Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)
- [[Documentación de entrega Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)

### Referencia histórica — Hito 1

La especificación original corresponde a la fase inicial del proyecto.

**Tag histórico:** `hito-1`  
**Commit histórico:** `f787a1cde3f4aa2faaa26809bffa740ddd4be105`

La información del Hito 1 se conserva como antecedente de evolución y no debe interpretarse como descripción de la arquitectura operativa 0.3.0.

---

**Desarrollado por Grupo 1 — StyleNow**  
**Documento de referencia: Especificación del Producto, Hito 3 — Backend 0.3.0.**