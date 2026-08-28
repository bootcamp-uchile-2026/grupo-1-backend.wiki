# Especificación del Producto — StyleNow

## 1. Identificación del producto

**Nombre del producto:** StyleNow  
**Tipo de producto:** Plataforma Ecommerce de moda  
**Proyecto:** Bootcamp Backend  
**Hito:** Hito 1  
**Backend:** NestJS / TypeScript  
**Arquitectura de comunicación:** API REST  
**Documentación API:** OpenAPI / Swagger  

---

# 2. Descripción general

StyleNow es una plataforma ecommerce orientada a la comercialización y exploración de productos de moda.

El sistema permitirá a los usuarios consultar productos, navegar por categorías y colecciones, buscar artículos utilizando filtros, revisar información detallada de cada producto y gestionar funcionalidades asociadas a la experiencia de compra.

El producto considera como principales áreas de navegación:

- Home.
- Productos.
- Categorías.
- Colecciones.
- Búsqueda.
- Ficha de producto.
- Carrito.
- Favoritos.
- Registro.
- Inicio de sesión.
- Mi Cuenta.
- Comunidad.
- Ayuda.

El Backend tiene como responsabilidad proporcionar los contratos HTTP y servicios necesarios para soportar progresivamente estas funcionalidades.

---

# 3. Objetivo del producto

El objetivo de StyleNow es proporcionar una experiencia digital de compra de moda que permita al usuario:

- Descubrir productos.
- Consultar novedades.
- Consultar ofertas.
- Navegar por categorías.
- Buscar productos.
- Aplicar filtros.
- Revisar información detallada.
- Seleccionar variantes de producto.
- Agregar productos al carrito.
- Guardar productos favoritos.
- Registrarse.
- Iniciar sesión.
- Consultar contenido de comunidad.

La plataforma deberá evolucionar incrementalmente durante los diferentes Hitos del proyecto.

---

# 4. Objetivo Backend Hito 1

El objetivo específico del Backend durante el Hito 1 es:

> Construir la base de la API que soportará las funcionalidades principales del producto y establecer las definiciones necesarias para próximos hitos.

Durante este Hito se prioriza:

- Creación del proyecto NestJS.
- Organización inicial del Backend.
- Identificación de dominios.
- Identificación de funcionalidades.
- Definición de servicios HTTP.
- Controllers.
- Services.
- DTO de entrada.
- DTO de salida.
- Documentación OpenAPI / Swagger.
- Datos simulados en memoria.
- Flujo Git definido.
- Versionamiento del Hito.

---

# 5. Usuarios del sistema

## Usuario visitante

Usuario que ingresa al ecommerce sin autenticarse.

Puede principalmente:

- Navegar por productos.
- Consultar categorías.
- Consultar colecciones.
- Buscar productos.
- Aplicar filtros.
- Consultar una ficha de producto.
- Consultar contenido público de comunidad.

---

## Usuario registrado

Usuario que posee una cuenta dentro de StyleNow.

Además de las funcionalidades públicas podrá progresivamente:

- Gestionar carrito.
- Guardar favoritos.
- Consultar información personal.
- Consultar pedidos.
- Gestionar otras funcionalidades asociadas a su cuenta.

Durante el Hito 1 solamente se establecen algunos de estos contratos básicos.

---

# 6. Estructura funcional del producto

La definición funcional se construye a partir del sitemap y los wireframes del proyecto.

## Home

La página Home funciona como punto principal de entrada al ecommerce.

Debe permitir presentar información como:

- Nueva colección.
- Novedades.
- Ofertas.
- Categorías destacadas.
- Productos destacados.
- Inspiración.
- Acceso al buscador.
- Acceso a registro.
- Acceso a inicio de sesión.
- Acceso al carrito.

---

# 7. Catálogo de productos

El catálogo permite consultar productos disponibles dentro del ecommerce.

El Backend debe permitir obtener productos utilizando diferentes criterios.

Los principales filtros identificados son:

- Texto de búsqueda.
- Categoría.
- Talla.
- Color.
- Precio mínimo.
- Precio máximo.
- Novedad.
- Oferta.
- Orden.
- Página.
- Límite de resultados.

Contrato principal:

```http
GET /productos
```

Ejemplo:

```http
GET /productos?categoria=mujer&color=negro&talla=M&pagina=1&limite=12
```

Esta decisión permite reutilizar un único servicio HTTP para diferentes vistas del ecommerce.

---

# 8. Ficha de producto

La ficha de producto presenta información detallada de un artículo.

Entre los elementos identificados en el diseño se encuentran:

- Nombre.
- Precio.
- Descripción.
- Imágenes.
- Estado de novedad.
- Color.
- Tallas.
- Variantes.
- Stock.
- Información adicional.
- Valoración visual.
- Acción de agregar al carrito.
- Acción de agregar a favoritos.
- Guía de tallas.

Contrato principal:

```http
GET /productos/:id
```

---

# 9. Categorías

El ecommerce organiza sus productos mediante categorías.

Entre las áreas visuales definidas se encuentran:

- Mujer.
- Hombre.
- Niño.
- Vestuario.
- Calzado.
- Accesorios.
- Novedades.
- Ofertas.

El Backend define un servicio reutilizable para obtener estas categorías.

```http
GET /categorias
```

También se considera:

```http
GET /categorias?destacada=true
```

Esto permite que Home consulte únicamente las categorías que deban visualizarse como destacadas.

---

# 10. Colecciones

Las colecciones permiten agrupar productos bajo conceptos comerciales o visuales.

Contrato:

```http
GET /colecciones
```

Este servicio puede ser utilizado desde Home u otras áreas del ecommerce.

---

# 11. Búsqueda y filtrado

La búsqueda forma parte del catálogo de productos.

En lugar de crear un servicio independiente para cada combinación de búsqueda, se utiliza:

```http
GET /productos
```

con Query Parameters.

Ejemplo:

```http
GET /productos?search=vestido
```

Ejemplo con filtros:

```http
GET /productos?search=vestido&color=negro&precioMax=50000
```

Esta decisión reduce duplicación y permite extender el catálogo progresivamente.

---

# 12. Registro de usuario

El sitemap incluye la opción de registro de usuario.

Contrato definido:

```http
POST /auth/registro
```

El Backend recibe información mediante un DTO de entrada.

Ejemplo conceptual:

```json
{
  "nombre": "Usuario",
  "correoElectronico": "usuario@email.com",
  "contrasena": "password"
}
```

Durante el Hito 1 la información es gestionada únicamente en memoria.

---

# 13. Inicio de sesión

Contrato definido:

```http
POST /auth/login
```

Permite comprobar los datos de acceso utilizando los usuarios disponibles en memoria.

La implementación del Hito 1 no utiliza:

- JWT.
- Guards.
- Sesiones persistentes.
- Base de datos.

Estas funcionalidades serán incorporadas en etapas posteriores cuando formen parte del alcance académico.

---

# 14. Cierre de sesión

Se establece el contrato:

```http
POST /auth/logout
```

En el Hito 1 funciona como contrato básico de API.

La administración real de tokens o sesiones pertenece a etapas posteriores.

---

# 15. Carrito

El carrito representa uno de los principales flujos del ecommerce.

Se definieron las siguientes operaciones:

## Consultar carrito

```http
GET /usuarios/:usuarioId/carrito
```

## Agregar producto

```http
POST /usuarios/:usuarioId/carrito/items
```

## Modificar cantidad

```http
PATCH /usuarios/:usuarioId/carrito/items/:varianteId
```

## Eliminar producto

```http
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

Estas operaciones permiten representar el flujo básico:

```text
Producto
   ↓
Seleccionar variante
   ↓
Agregar al carrito
   ↓
Modificar cantidad
   ↓
Eliminar producto
```

---

# 16. Favoritos

El producto incluye una funcionalidad para guardar productos favoritos.

Contrato definido para el Hito 1:

```http
POST /usuarios/:usuarioId/favoritos
```

Esta funcionalidad podrá ampliarse en próximos Hitos con operaciones adicionales de consulta y eliminación.

---

# 17. Comunidad

El sitemap contempla un área de Comunidad con contenido tipo Posts.

El contrato identificado para el Hito 1 es:

```http
GET /posts
```

El wireframe disponible presenta contenido de consulta, por lo que durante este Hito no se implementaron operaciones de creación, comentarios o likes.

Estas funcionalidades podrán considerarse posteriormente si el producto las requiere.

---

# 18. Mi Cuenta

El sitemap identifica una sección Mi Cuenta con funcionalidades como:

- Datos personales.
- Medios de pago.
- Favoritos.
- Pedidos.
- Seguimiento.

Durante el Hito 1 no se implementa la totalidad de estos servicios.

Su identificación permite establecer funcionalidades para próximos Hitos.

---

# 19. Ayuda

El sitemap incluye:

- Cambios y devoluciones.
- Envíos.
- Preguntas frecuentes.
- Contacto.

En los wireframes actuales estas áreas corresponden principalmente a información para el usuario.

Por esta razón no todas requieren actualmente un servicio Backend específico.

---

# 20. Principales dominios Backend identificados

La arquitectura inicial del Backend quedó organizada utilizando los siguientes dominios:

```text
Productos
Categorías
Colecciones
Autenticación
Carrito
Favoritos
Comunidad
```

Estos dominios permiten agrupar funcionalidades relacionadas y evitar crear Controllers por cada pantalla del frontend.

---

# 21. Arquitectura inicial

La arquitectura utilizada durante el Hito 1 es:

```text
Frontend / Mobile
        ↓
     HTTP REST
        ↓
    Controller
        ↓
       DTO
        ↓
     Service
        ↓
 Datos en memoria
```

Cada capa tiene una responsabilidad definida.

---

# 22. Controllers

Los Controllers exponen los servicios HTTP.

Se implementaron:

```text
ProductosController
AuthController
CarritoController
CategoriasController
ColeccionesController
FavoritosController
ComunidadController
```

Un Controller puede contener múltiples operaciones HTTP.

Por lo tanto:

> La cantidad de Controllers no representa la cantidad total de servicios HTTP.

---

# 23. Services

Los Services contienen la lógica básica de cada dominio.

Se implementaron:

```text
ProductosService
AuthService
CarritoService
CategoriasService
ColeccionesService
FavoritosService
ComunidadService
```

Durante el Hito 1 trabajan utilizando estructuras de datos en memoria.

---

# 24. DTO de entrada

Los DTO permiten establecer el formato de la información que recibe la API.

Entre los principales DTO de entrada se encuentran:

```text
FiltrarProductosDto
RegistrarUsuarioDto
LoginDto
AgregarItemCarritoDto
ActualizarCantidadDto
AgregarFavoritoDto
```

---

# 25. DTO de salida

Los DTO de salida definen de forma explícita qué información entrega cada servicio.

Entre ellos:

```text
ProductoResponseDto
ProductosPaginadosResponseDto
ProductoDetalleResponseDto
VarianteResponseDto
CategoriaResponseDto
ColeccionResponseDto
UsuarioResponseDto
AuthResponseDto
MensajeResponseDto
ItemCarritoResponseDto
CarritoResponseDto
FavoritoResponseDto
PostResponseDto
```

---

# 26. Documentación API

Los contratos HTTP se encuentran documentados mediante:

```text
OpenAPI / Swagger
```

La documentación permite visualizar:

- Controllers.
- Métodos HTTP.
- Endpoints.
- Parámetros.
- Query Parameters.
- Request Body.
- DTO.
- Responses.
- Ejemplos.

Swagger funciona además como contrato entre Backend, Frontend y Mobile.

---

# 27. Principales decisiones técnicas

## NestJS

Se utiliza NestJS como framework Backend debido a su estructura basada en:

- Modules.
- Controllers.
- Services.
- DTO.
- Decorators.

---

## API REST

Los servicios son expuestos utilizando operaciones HTTP.

Principalmente:

```text
GET
POST
PATCH
DELETE
```

---

## Organización por dominio

Los servicios se agrupan de acuerdo con conceptos funcionales del producto y no por página.

Ejemplo:

```text
ProductosController
```

puede soportar:

- Catálogo.
- Búsqueda.
- Novedades.
- Ofertas.
- Filtros.
- Ficha de producto.

---

## Reutilización de endpoints

Se evita crear rutas duplicadas.

Por ejemplo:

```http
GET /productos
```

puede soportar diferentes necesidades utilizando Query Parameters.

---

## Datos en memoria

Durante el Hito 1 se utilizan datos almacenados en memoria.

Esta es una decisión de alcance correspondiente a la etapa académica actual.

---

# 28. Elementos fuera del alcance del Hito 1

No se implementan todavía:

```text
Base de datos
ORM
JWT
Guards
Hash de contraseñas
Persistencia permanente
Microservicios
Redis
Colas
```

Estos elementos deberán incorporarse solamente cuando correspondan a los próximos Hitos.

---

# 29. Criterio de evolución

StyleNow se desarrollará incrementalmente.

El Hito 1 establece:

```text
Arquitectura
      +
Contratos HTTP
      +
Controllers
      +
Services
      +
DTO
      +
Swagger
```

Los próximos Hitos podrán incorporar:

```text
Persistencia
      ↓
Autenticación real
      ↓
Reglas de negocio
      ↓
Nuevos servicios
      ↓
Integración completa
```

---

# 30. Resultado del Hito 1

El Backend finaliza el Hito 1 con una base:

- Ejecutable.
- Organizada.
- Documentada.
- Versionada.
- Preparada para integración.
- Preparada para continuar su evolución.

La entrega estable se encuentra identificada mediante:

```text
Tag: hito-1
```

Commit:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```