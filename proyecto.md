<html>
<body>
<!--StartFragment--><h1><span>StyleNow — Backend</span></h1><p><strong><span>API REST para plataforma e-commerce de moda</span></strong></p><p><strong><span>Proyecto:</span></strong><span> Bootcamp Backend — Universidad de Chile</span><br><strong><span>Equipo:</span></strong><span> Grupo 1 — StyleNow</span><br><strong><span>Versión de referencia:</span></strong><span> 0.3.0</span><br><strong><span>Hito:</span></strong><span> 3</span><br><strong><span>Estado:</span></strong><span> Código integrado en </span><code><span>develop</span></code><span>; despliegue y cierre académico sujetos a verificación.</span></p><div><hr></div><h2><span>Descripción del proyecto</span></h2><p><strong><span>StyleNow</span></strong><span> es una plataforma de comercio electrónico orientada a la exploración y compra de productos de moda.</span></p><p><span>El Backend está desarrollado con </span><strong><span>NestJS 11 y TypeScript</span></strong><span>, utilizando </span><strong><span>TypeORM y MySQL 8.4</span></strong><span> para la persistencia de datos.</span></p><p><span>Expone una API REST documentada con Swagger/OpenAPI que proporciona servicios de catálogo, autenticación, compras, perfiles, contenido editorial y operaciones comerciales.</span></p><p><span>La arquitectura organiza las funcionalidades mediante controladores, servicios, contratos de repositorio y adaptadores de persistencia, promoviendo separación de responsabilidades y reutilización.</span></p><h2><span>Tecnologías</span></h2>
Componente | Tecnología
-- | --
Lenguaje | TypeScript
Framework | NestJS 11
Base de datos | MySQL 8.4
ORM | TypeORM
API | REST / JSON
Autenticación | JWT Bearer
Seguridad | Guards, validación, autorización
Documentación | Swagger / OpenAPI
Contenedores | Docker
Control de versiones | Git y GitHub
Calidad | Pruebas unitarias y E2E

<p><span>La arquitectura evolucionó desde un prototipo con datos en memoria hacia un Backend SQL con autenticación y operaciones transaccionales.</span></p><h2><span>Repositorio y documentación oficial</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md"><span>README técnico</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md"><span>MER físico Hito 3</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md"><span>Documentación de entrega</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/pull/52"><span>Pull Request de integración #52</span></a></p></li></ul><div><hr></div><p><strong><span>Desarrollado por Grupo 1 — StyleNow</span></strong><br><strong><span>Bootcamp Backend — Universidad de Chile</span></strong></p><p><strong><span>Versión de documentación:</span></strong><span> 0.3.0 — Hito 3.</span></p><!--EndFragment-->
</body>
</html># StyleNow — Backend

**API REST para plataforma e-commerce de moda**

**Proyecto:** Bootcamp Backend — Universidad de Chile  
**Equipo:** Grupo 1 — StyleNow  
**Versión de referencia:** 0.3.0  
**Hito:** 3  
**Estado:** Código integrado en `develop`; despliegue y cierre académico sujetos a verificación.

---

## Descripción del proyecto

**StyleNow** es una plataforma de comercio electrónico orientada a la exploración y compra de productos de moda.

El Backend está desarrollado con **NestJS 11 y TypeScript**, utilizando **TypeORM y MySQL 8.4** para la persistencia de datos.

Expone una API REST documentada con Swagger/OpenAPI que proporciona servicios de catálogo, autenticación, compras, perfiles, contenido editorial y operaciones comerciales.

La arquitectura organiza las funcionalidades mediante controladores, servicios, contratos de repositorio y adaptadores de persistencia, promoviendo separación de responsabilidades y reutilización.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Lenguaje | TypeScript |
| Framework | NestJS 11 |
| Base de datos | MySQL 8.4 |
| ORM | TypeORM |
| API | REST / JSON |
| Autenticación | JWT Bearer |
| Seguridad | Guards, validación, autorización |
| Documentación | Swagger / OpenAPI |
| Contenedores | Docker |
| Control de versiones | Git y GitHub |
| Calidad | Pruebas unitarias y E2E |

## Arquitectura general

```text
Frontend React
      |
      | HTTP / JSON
      v
NestJS REST API
      |
      v
Controllers
      |
      v
DTO / Pipes / Guards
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

La versión 0.3.0 requiere MySQL para iniciar y operar. No utiliza repositorios dummy como mecanismo de persistencia alternativo.

## Documentación técnica

| Página | Descripción |
|---|---|
| [[Especificación del Producto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Especificaci%C3%B3n-del-Producto)](Especificación-del-Producto) | Visión general, objetivos, arquitectura y alcance. |
| [[Arquitectura Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Arquitectura-Backend)](Arquitectura-Backend) | Capas, módulos y persistencia. |
| [[API y Endpoints](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/API-y-Endpoints)](API-y-Endpoints) | Contratos HTTP del sistema. |
| [[Controllers y Services](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Controllers-y-Services)](Controllers-y-Services) | Responsabilidades de los componentes. |
| [[DTOs](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/DTOs)](DTOs) | Validación y contratos de entrada y salida. |
| [[Swagger](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Swagger)](Swagger) | Documentación OpenAPI. |
| [[Flujo de Git](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Flujo-de-Git)](Flujo-de-Git) | Ramas, commits y Pull Requests. |
| [[Alcance Hito 1](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Alcance-Hito-1)](Alcance-Hito-1) | Antecedentes históricos del proyecto. |

## Documentación por funcionalidad

| Página | Funcionalidad |
|---|---|
| [[Home](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Home)](Home) | Productos, novedades, ofertas y categorías. |
| [[Header](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Header)](Header) | Búsqueda, registro, login y navegación. |
| [[Ficha de Producto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Ficha-de-Producto)](Ficha-de-Producto) | Detalle, variantes, imágenes y stock. |
| [[Carrito compras](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Carrito-compras)](Carrito-compras) | Gestión del carrito y cantidades. |
| [[Cambios y devoluciones](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Cambios-y-devoluciones)](Cambios-y-devoluciones) | Solicitudes sobre pedidos y seguimiento de eventos. |
| [[Comunidad](https://github.com/bootcamp-uchile-2026/grupo-1-backend/wiki/proyecto/Comunidad)](Comunidad) | Consulta de contenido editorial. |

Los enlaces utilizan los nombres previstos de las páginas de la Wiki. Si alguna página fue creada con otro nombre, deberá ajustarse el enlace correspondiente.

## Funcionalidades Backend

### Catálogo y contenido

- Productos y variantes.
- Búsqueda y filtros.
- Categorías.
- Colecciones editoriales.
- Looks.
- Publicaciones de Comunidad.
- Imágenes y galerías de productos.

### Usuarios y seguridad

- Registro de usuarios.
- Inicio de sesión mediante JWT.
- Contraseñas protegidas con scrypt.
- Consulta y actualización de perfiles.
- Cambio de contraseña.
- Direcciones.
- Autorización de recursos privados.

### Compras

- Carrito de compras.
- Favoritos.
- Checkout transaccional.
- Pedidos e historial.
- Validación y descuento de stock.

### Servicios complementarios

- Alertas de precio.
- Alertas de reposición.
- Cambios y devoluciones.
- Seguimiento logístico.
- Operaciones de envío autorizadas.

## Principales endpoints

### Catálogo

```http
GET /productos
GET /productos/:id
GET /categorias
GET /colecciones
GET /looks
GET /posts
```

### Autenticación

```http
POST /auth/registro
POST /auth/login
POST /auth/logout
```

### Usuarios y compras

```http
GET  /usuarios/:usuarioId
GET  /usuarios/:usuarioId/carrito
POST /usuarios/:usuarioId/carrito/items
GET  /usuarios/:usuarioId/favoritos
POST /usuarios/:usuarioId/favoritos
POST /pedidos
GET  /usuarios/:usuarioId/pedidos
```

### Documentación interactiva

Con la configuración local predeterminada:

```text
http://localhost:3000/api
```

OpenAPI JSON:

```text
http://localhost:3000/api-json
```

Las rutas comerciales no tienen prefijo global `/api`.

## Persistencia y transacciones

MySQL constituye la fuente operativa de información.

El Backend utiliza TypeORM para administrar la persistencia de:

- Productos, categorías y variantes.
- Usuarios y credenciales.
- Carritos y favoritos.
- Direcciones.
- Pedidos.
- Looks y alertas.
- Solicitudes de cambios y devoluciones.
- Operaciones logísticas.
- Asociaciones de imágenes.

Las operaciones críticas utilizan transacciones y mecanismos de rollback para proteger la consistencia de los datos.

El checkout revalida stock, registra el pedido, descuenta inventario y vacía el carrito dentro del proceso transaccional.

## Seguridad

La implementación incluye:

- Autenticación JWT Bearer.
- Hash de contraseñas mediante scrypt.
- Validación de datos mediante DTO.
- Pipes para parámetros.
- Guards de autenticación.
- Controles de propiedad de recursos.
- Permisos administrativos específicos.
- Errores HTTP estructurados.
- Registro de solicitudes sin exponer credenciales ni cuerpos sensibles.

El cierre de sesión actual no revoca inmediatamente los JWT. Los clientes deben descartar el token y respetar su expiración.

## Calidad y pruebas

La versión 0.3.0 incorpora:

- Compilación TypeScript.
- Validación de estilo con ESLint y Prettier.
- Pruebas unitarias.
- Pruebas de extremo a extremo.
- Laboratorios MySQL aislados.
- Verificaciones de configuración y arranque.
- Pruebas de autenticación.
- Pruebas de persistencia y transacciones.

La evidencia técnica de las pruebas se documenta en los entregables del Hito 3.

## Limitaciones conocidas

StyleNow es un proyecto académico con funcionalidades comerciales implementadas parcialmente.

La versión actual no incluye:

- Cobros reales mediante pasarelas de pago.
- Reembolsos automáticos.
- Notificaciones automáticas de alertas.
- Recuperación automática de contraseñas.
- Refresh tokens.
- Revocación inmediata de JWT.
- Comentarios y likes en Comunidad.
- Integración completa con transportistas externos.

Estas capacidades corresponden a posibles evoluciones posteriores.

## Evolución del proyecto

| Hito | Objetivo |
|---|---|
| Hito 1 | Estructura inicial, controladores, DTO y contratos REST. |
| Hito 2 | Evolución de arquitectura, reglas y preparación de persistencia. |
| Hito 3 | Persistencia MySQL, seguridad, integración y pruebas. |

La arquitectura evolucionó desde un prototipo con datos en memoria hacia un Backend SQL con autenticación y operaciones transaccionales.

## Repositorio y documentación oficial

- [[Repositorio Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[README técnico](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
- [[MER físico Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)
- [[Documentación de entrega](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)
- [[Pull Request de integración #52](https://github.com/bootcamp-uchile-2026/grupo-1-backend/pull/52)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/pull/52)

---

**Desarrollado por Grupo 1 — StyleNow**  
**Bootcamp Backend — Universidad de Chile**

**Versión de documentación:** 0.3.0 — Hito 3.