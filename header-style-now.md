<html>
<body>
<!--StartFragment--><h1><span>Header — Servicios Backend StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Versión:</span></strong><span> 0.3.0 — Hito 3</span><br><strong><span>Tecnologías:</span></strong><span> NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI</span><br><strong><span>Estado:</span></strong><span> Búsqueda, registro, autenticación, perfil y carrito implementados.</span></p><div><hr></div><h2><span>1. Objetivo</span></h2><p><span>El </span><strong><span>Header</span></strong><span> es un componente global de navegación reutilizado por las diferentes páginas de StyleNow.</span></p><p><span>Su objetivo es proporcionar acceso a las principales funcionalidades de la plataforma, incluyendo:</span></p><ul><li><p><span>Navegación general.</span></p></li><li><p><span>Buscador de productos.</span></p></li><li><p><span>Registro de usuarios.</span></p></li><li><p><span>Inicio de sesión.</span></p></li><li><p><span>Identificación del usuario autenticado.</span></p></li><li><p><span>Acceso a Mi Cuenta.</span></p></li><li><p><span>Cierre de sesión.</span></p></li><li><p><span>Carrito de compras.</span></p></li><li><p><span>Looks.</span></p></li><li><p><span>Comunidad.</span></p></li><li><p><span>Ayuda.</span></p></li></ul><p><span>El Header combina navegación del Frontend con servicios REST del Backend.</span></p><p><span>No requiere un controlador exclusivo.</span></p><h2><span>2. Estructura funcional</span></h2><pre><code><span>HEADER
│
├── Logo StyleNow
│   └── Navegación a Home
│
├── Menú de categorías
│   └── Navegación al catálogo
│
├── Buscador
│   └── GET /productos?search={texto}
│
├── Registro
│   └── POST /auth/registro
│
├── Inicio de sesión
│   └── POST /auth/login
│
├── Usuario autenticado
│   ├── Datos recibidos en login
│   ├── GET /usuarios/:usuarioId
│   └── POST /auth/logout
│
├── Carrito
│   └── GET /usuarios/:usuarioId/carrito
│
└── Navegación
    ├── Looks
    ├── Comunidad
    └── Ayuda</span></code></pre><p><span>Las acciones de navegación, como hacer clic en el logo, no necesitan por sí mismas una petición HTTP al Backend.</span></p><h2><span>3. Arquitectura Backend</span></h2><p><span>El componente Header utiliza recursos existentes organizados por dominio.</span></p><pre><code><span>Frontend React — Header
         |
         | HTTP / JSON
         v
NestJS Controllers
         |
         ├── ProductosController
         ├── AuthController
         ├── UsuariosController
         └── CarritoController
                 |
                 v
           Services
                 |
                 v
        Puertos de repositorio
                 |
                 v
        Adaptadores TypeORM
                 |
                 v
             MySQL 8.4</span></code></pre><p><span>El Backend mantiene las reglas de autenticación, autorización y acceso a datos.</span></p><p><span>El Frontend administra la presentación, navegación y estado visual del Header.</span></p><h2><span>4. Controladores utilizados</span></h2>
Controller | Responsabilidad
-- | --
ProductosController | Búsqueda de productos.
AuthController | Registro, login y logout.
UsuariosController | Consulta del perfil autenticado.
CarritoController | Recuperar el carrito y sus totales.

<h2><span>19. Referencias técnicas</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio StyleNow Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/productos.controller.ts"><span>ProductosController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/auth.controller.ts"><span>AuthController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/usuarios.controller.ts"><span>UsuariosController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts"><span>CarritoController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/auth-response.dto.ts"><span>AuthResponseDto</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/productos-paginados-response.dto.ts"><span>ProductosPaginadosResponseDto</span></a></p></li></ul><div><hr></div><p><strong><span>Desarrollado por Grupo 1 — StyleNow</span></strong></p><p><strong><span>Estado Hito 3:</span></strong><span> Header integrado con los servicios de búsqueda, registro, autenticación JWT, perfil y carrito, manteniendo la separación entre responsabilidades del Frontend y Backend.</span></p><!--EndFragment-->
</body>
</html># Header — Servicios Backend StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Versión:** 0.3.0 — Hito 3  
**Tecnologías:** NestJS 11 · TypeORM · MySQL 8.4 · JWT · Swagger/OpenAPI  
**Estado:** Búsqueda, registro, autenticación, perfil y carrito implementados.

---

## 1. Objetivo

El **Header** es un componente global de navegación reutilizado por las diferentes páginas de StyleNow.

Su objetivo es proporcionar acceso a las principales funcionalidades de la plataforma, incluyendo:

- Navegación general.
- Buscador de productos.
- Registro de usuarios.
- Inicio de sesión.
- Identificación del usuario autenticado.
- Acceso a Mi Cuenta.
- Cierre de sesión.
- Carrito de compras.
- Looks.
- Comunidad.
- Ayuda.

El Header combina navegación del Frontend con servicios REST del Backend.

No requiere un controlador exclusivo.

## 2. Estructura funcional

```text
HEADER
│
├── Logo StyleNow
│   └── Navegación a Home
│
├── Menú de categorías
│   └── Navegación al catálogo
│
├── Buscador
│   └── GET /productos?search={texto}
│
├── Registro
│   └── POST /auth/registro
│
├── Inicio de sesión
│   └── POST /auth/login
│
├── Usuario autenticado
│   ├── Datos recibidos en login
│   ├── GET /usuarios/:usuarioId
│   └── POST /auth/logout
│
├── Carrito
│   └── GET /usuarios/:usuarioId/carrito
│
└── Navegación
    ├── Looks
    ├── Comunidad
    └── Ayuda
```

Las acciones de navegación, como hacer clic en el logo, no necesitan por sí mismas una petición HTTP al Backend.

## 3. Arquitectura Backend

El componente Header utiliza recursos existentes organizados por dominio.

```text
Frontend React — Header
         |
         | HTTP / JSON
         v
NestJS Controllers
         |
         ├── ProductosController
         ├── AuthController
         ├── UsuariosController
         └── CarritoController
                 |
                 v
           Services
                 |
                 v
        Puertos de repositorio
                 |
                 v
        Adaptadores TypeORM
                 |
                 v
             MySQL 8.4
```

El Backend mantiene las reglas de autenticación, autorización y acceso a datos.

El Frontend administra la presentación, navegación y estado visual del Header.

## 4. Controladores utilizados

| Controller | Responsabilidad |
|---|---|
| `ProductosController` | Búsqueda de productos. |
| `AuthController` | Registro, login y logout. |
| `UsuariosController` | Consulta del perfil autenticado. |
| `CarritoController` | Recuperar el carrito y sus totales. |

Adicionalmente, `CategoriasController` puede alimentar dinámicamente un menú de categorías mediante `GET /categorias`.

## 5. Operaciones HTTP

| Método | Endpoint | Controller | Función |
|---|---|---|---|
| GET | `/productos?search={texto}` | ProductosController | Buscar productos. |
| POST | `/auth/registro` | AuthController | Registrar usuario. |
| POST | `/auth/login` | AuthController | Iniciar sesión. |
| POST | `/auth/logout` | AuthController | Confirmar cierre de sesión. |
| GET | `/usuarios/:usuarioId/carrito` | CarritoController | Consultar carrito. |
| GET | `/usuarios/:usuarioId` | UsuariosController | Consultar perfil actualizado. |

**Total: 6 operaciones**, considerando la consulta opcional del perfil.

La búsqueda con distintos textos utiliza una única operación HTTP.

## 6. ProductosController — Buscador

**Ruta base:**

```http
/productos
```

### Buscar productos

```http
GET /productos?search=vestido
```

Ejemplos:

```http
GET /productos?search=vestido
GET /productos?search=chaqueta
GET /productos?search=zapatillas
```

### DTO de entrada

`FiltrarProductosDto`

El parámetro `search` permite realizar coincidencias parciales sobre nombre y descripción, sin distinguir mayúsculas ni tildes.

### DTO de salida

`ProductosPaginadosResponseDto`

La respuesta contiene:

```text
productos[]
pagina
limite
total
```

### Ejemplo de respuesta

```json
{
  "productos": [
    {
      "id": 1,
      "nombre": "Vestido de lino blanco",
      "precio": 29990,
      "imagenUrl": "https://cdn.stylenow.cl/productos/vestido-lino.jpg",
      "categoria": "mujer",
      "novedad": true,
      "oferta": false
    }
  ],
  "pagina": 1,
  "limite": 12,
  "total": 1
}
```

*Ejemplo ilustrativo del contrato, no un resultado verificado en la base actual.*

### Consideraciones

- La búsqueda es pública.
- No requiere JWT.
- Admite paginación.
- Puede combinarse con filtros adicionales.
- Una búsqueda sin coincidencias devuelve HTTP 200 y una lista vacía.

No se implementa un `BusquedaController` independiente.

## 7. AuthController

**Ruta base:**

```http
/auth
```

El controlador ofrece tres operaciones:

```http
POST /auth/registro
POST /auth/login
POST /auth/logout
```

Las tres rutas son públicas.

### 7.1. Registro de usuario

**Endpoint:**

```http
POST /auth/registro
```

**DTO de entrada:** `RegistrarUsuarioDto`

Campos:

| Campo | Tipo | Obligatorio |
|---|---|---|
| `nombre` | string | Sí |
| `correoElectronico` | string | Sí |
| `contrasena` | string | Sí |

Ejemplo:

```json
{
  "nombre": "Cliente Demo",
  "correoElectronico": "cliente.demo@example.com",
  "contrasena": "ClaveDeEjemplo2026"
}
```

La contraseña del ejemplo es exclusivamente ilustrativa y no debe utilizarse como credencial compartida de producción.

### Comportamiento

El Backend:

1. Valida los datos recibidos.
2. Verifica que el correo no esté registrado.
3. Genera un hash scrypt de la contraseña con sal aleatoria.
4. Crea el usuario y su credencial.
5. Crea el carrito inicial.
6. Confirma la operación mediante una transacción SQL.

**DTO de salida:** `UsuarioResponseDto`

**Respuesta exitosa:** HTTP 201 Created.

Un correo duplicado devuelve HTTP 409 Conflict.

Las contraseñas nunca se devuelven en la respuesta.

## 8. Inicio de sesión

### Endpoint

```http
POST /auth/login
```

**DTO de entrada:** `LoginDto`

Ejemplo:

```json
{
  "correoElectronico": "cliente.demo@example.com",
  "contrasena": "ClaveDeEjemplo2026"
}
```

El Backend verifica las credenciales almacenadas.

### DTO de salida

`AuthResponseDto`

Contiene:

| Campo | Descripción |
|---|---|
| `mensaje` | Confirmación de autenticación. |
| `usuario` | Información pública del usuario. |
| `accessToken` | JWT de acceso. |
| `tipoToken` | Bearer. |
| `expiraEnSegundos` | Vigencia del token. |

### Ejemplo estructural

```json
{
  "mensaje": "Inicio de sesion correcto",
  "usuario": {
    "id": 15,
    "nombre": "Cliente Demo",
    "correoElectronico": "cliente.demo@example.com"
  },
  "accessToken": "JWT_GENERADO_POR_EL_SERVIDOR",
  "tipoToken": "Bearer",
  "expiraEnSegundos": 3600
}
```

**Respuesta exitosa:** HTTP 200 OK.

Credenciales incorrectas generan HTTP 401 Unauthorized.

El token real debe mantenerse protegido y no publicarse en repositorios, capturas o documentación.

## 9. Estado de sesión en el Header

La versión 0.3.0 no implementa:

```http
GET /auth/me
```

Para mostrar inicialmente la identidad del usuario, el Frontend utiliza los datos de `AuthResponseDto.usuario` recibidos durante el login.

### Usuario no autenticado

```text
HEADER
│
├── Sign Up
├── Sign In
└── Carrito / acceso a login
```

### Usuario autenticado

```text
HEADER
│
├── Nombre del usuario
├── Mi Cuenta
├── Carrito
└── Cerrar sesión
```

### Consulta del perfil

Cuando necesita información actualizada, el Frontend puede utilizar:

```http
GET /usuarios/:usuarioId
Authorization: Bearer {accessToken}
```

**Controller:** `UsuariosController`

**DTO de salida:** `UsuarioDetalleResponseDto`

Esta consulta permite recuperar información del perfil desde el Backend.

La consulta del perfil no sustituye las validaciones de autenticación y expiración del JWT.

## 10. Cierre de sesión

### Endpoint

```http
POST /auth/logout
```

**Controller:** `AuthController`

**DTO de salida:** `MensajeResponseDto`

**Respuesta exitosa:** HTTP 200 OK.

El servicio confirma el cierre de sesión.

### Comportamiento del Frontend

Después del logout, el cliente debe:

- Descartar el access token.
- Limpiar los datos privados de sesión.
- Actualizar el Header al estado de visitante.
- Impedir nuevas operaciones autenticadas sin iniciar sesión.

**Limitación de seguridad conocida:** el endpoint no revoca el JWT en el servidor. Un token previamente copiado puede continuar siendo válido hasta su expiración.

La versión actual tampoco implementa refresh tokens.

## 11. CarritoController

El Header muestra acceso al carrito y el contador de unidades.

### Endpoint

```http
GET /usuarios/:usuarioId/carrito
```

**Requiere:** JWT Bearer.

**DTO de salida:** `CarritoResponseDto`

La respuesta contiene:

```text
id
usuarioId
items[]
cantidadTotal
subtotal
```

### Ejemplo

```json
{
  "id": 5,
  "usuarioId": 15,
  "items": [],
  "cantidadTotal": 0,
  "subtotal": 0
}
```

*Datos ilustrativos.*

### Indicador del Header

El campo utilizado para mostrar la cantidad de unidades es:

```text
cantidadTotal
```

No debe utilizarse `cantidadItems`, ya que no forma parte del contrato actual.

El subtotal corresponde al monto calculado por el Backend.

Cuando se agrega, modifica o elimina una variante, el servicio devuelve el carrito completo recalculado. El Frontend puede actualizar el indicador directamente a partir de esa respuesta, sin realizar necesariamente una nueva consulta GET.

## 12. Navegación global

Algunos elementos del Header requieren únicamente navegación del Frontend.

| Elemento | Comportamiento |
|---|---|
| Logo | Navegar a Home. |
| Looks | Navegar a la página de looks. |
| Comunidad | Navegar a Comunidad. |
| Ayuda | Mostrar páginas informativas. |
| Menú | Abrir o cerrar navegación. |
| Categorías | Navegar al catálogo filtrado. |

Los recursos públicos disponibles para alimentar estas secciones incluyen:

```http
GET /categorias
GET /looks
GET /posts
```

Estas operaciones no forman parte del contrato mínimo del Header, pero pueden utilizarse para construir menús y contenido dinámico.

## 13. DTO utilizados

### DTO de entrada

| DTO | Uso |
|---|---|
| `FiltrarProductosDto` | Buscador. |
| `RegistrarUsuarioDto` | Registro. |
| `LoginDto` | Inicio de sesión. |

### DTO de salida

| DTO | Uso |
|---|---|
| `ProductosPaginadosResponseDto` | Resultados de búsqueda. |
| `ProductoResponseDto` | Productos del resultado. |
| `UsuarioResponseDto` | Usuario registrado o autenticado. |
| `AuthResponseDto` | Datos de login y JWT. |
| `UsuarioDetalleResponseDto` | Perfil actualizado. |
| `CarritoResponseDto` | Carrito y totales. |
| `MensajeResponseDto` | Confirmación de logout. |
| `ErrorResponseDto` | Errores estructurados. |

## 14. Seguridad

### Autenticación

El Backend utiliza JWT Bearer para proteger las operaciones privadas.

Las solicitudes autenticadas emplean:

```http
Authorization: Bearer {accessToken}
```

### Contraseñas

Las contraseñas se almacenan utilizando hashes scrypt con sal aleatoria.

No se almacenan ni devuelven contraseñas en texto plano.

### Autorización

El usuario autenticado solo puede acceder a recursos que le pertenecen o para los cuales dispone de autorización.

### Responsabilidad del Frontend

El Frontend debe:

- Proteger el token contra exposición.
- Gestionar la expiración de sesión.
- Evitar mostrar información privada después del logout.
- No almacenar contraseñas.
- No tratar el ID de usuario del URL como autorización suficiente.
- Utilizar HTTPS en entornos expuestos a Internet.

### Limitaciones conocidas

- No existe `GET /auth/me`.
- No hay revocación inmediata del JWT en logout.
- No existe refresh token.
- No hay recuperación automática de contraseña.
- No se implementa rate limiting de login y registro en la versión documentada.

## 15. Flujo funcional del Header

```text
HEADER — FRONTEND REACT
│
├── Logo
│   └── Navegación Home
│
├── Menú
│   └── Navegación / categorías
│
├── Buscador
│   └── GET /productos?search={texto}
│
├── Sign Up
│   └── POST /auth/registro
│
├── Sign In
│   └── POST /auth/login
│       ├── Validar credenciales
│       ├── Recibir JWT
│       └── Recibir usuario
│
├── Sesión autenticada
│   ├── Mostrar nombre
│   ├── GET /usuarios/:usuarioId
│   └── POST /auth/logout
│
├── Carrito
│   └── GET /usuarios/:usuarioId/carrito
│       ├── cantidadTotal
│       └── subtotal
│
└── Navegación
    ├── Looks
    ├── Comunidad
    └── Ayuda
```

## 16. Resumen de operaciones

| Controller | Operaciones HTTP utilizadas |
|---|---:|
| `ProductosController` | 1 |
| `AuthController` | 3 |
| `CarritoController` | 1 |
| **Subtotal principal** | **5** |
| `UsuariosController` | 1 opcional |
| **Total con consulta de perfil** | **6** |

Si el Header también consume el listado dinámico de categorías, se agrega `GET /categorias` como operación complementaria.

## 17. Decisión de arquitectura

No se implementa un `HeaderController`.

El Header es un componente de presentación que reutiliza servicios de:

- Productos.
- Autenticación.
- Usuarios.
- Carrito.
- Categorías, cuando corresponde.

Esta separación permite:

- Evitar duplicación de endpoints.
- Mantener contratos reutilizables.
- Centralizar la seguridad.
- Separar navegación de lógica de negocio.
- Facilitar el consumo desde React.
- Mantener la persistencia en MySQL.

## 18. Estado de implementación

| Funcionalidad | Estado |
|---|---|
| Navegación global | Responsabilidad Frontend |
| Búsqueda de productos | Implementado |
| Búsqueda paginada | Implementado |
| Registro de usuarios | Implementado |
| Hash seguro de contraseñas | Implementado |
| Login con JWT | Implementado |
| Consulta de perfil | Implementado |
| Logout con confirmación | Implementado |
| Consulta del carrito | Implementado |
| Contador `cantidadTotal` | Implementado |
| Consulta de categorías | Implementado |
| `GET /auth/me` | No implementado |
| Refresh tokens | No implementado |
| Revocación inmediata de JWT | No implementado |

## 19. Referencias técnicas

- [[Repositorio StyleNow Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[ProductosController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/productos.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/productos.controller.ts)
- [[AuthController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/auth.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/auth.controller.ts)
- [[UsuariosController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/usuarios.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/usuarios.controller.ts)
- [[CarritoController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/carrito.controller.ts)
- [[AuthResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/auth-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/auth-response.dto.ts)
- [[ProductosPaginadosResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/productos-paginados-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/productos-paginados-response.dto.ts)

---

**Desarrollado por Grupo 1 — StyleNow**

**Estado Hito 3:** Header integrado con los servicios de búsqueda, registro, autenticación JWT, perfil y carrito, manteniendo la separación entre responsabilidades del Frontend y Backend.