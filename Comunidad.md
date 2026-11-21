<html>
<body>
<!--StartFragment--><h1><span>Comunidad — Servicios Backend StyleNow</span></h1><p><strong><span>Proyecto:</span></strong><span> StyleNow — Bootcamp Backend Universidad de Chile</span><br><strong><span>Versión:</span></strong><span> 0.3.0 — Hito 3</span><br><strong><span>Tecnologías:</span></strong><span> NestJS 11 · TypeORM · MySQL 8.4 · Swagger/OpenAPI</span><br><strong><span>Estado:</span></strong><span> Consulta pública de publicaciones implementada.</span></p><div><hr></div><h2><span>1. Objetivo</span></h2><p><span>La sección </span><strong><span>Comunidad</span></strong><span> permite presentar publicaciones editoriales relacionadas con moda, tendencias, combinaciones de prendas e inspiración para los usuarios de StyleNow.</span></p><p><span>El Backend proporciona la información necesaria para que el Frontend muestre tarjetas de contenido de forma dinámica.</span></p><p><span>La implementación de Hito 3 contempla:</span></p><ul><li><p><span>Consultar publicaciones disponibles.</span></p></li><li><p><span>Obtener títulos y descripciones.</span></p></li><li><p><span>Obtener imágenes asociadas.</span></p></li><li><p><span>Renderizar contenido desde el Frontend.</span></p></li><li><p><span>Recuperar publicaciones mediante persistencia MySQL.</span></p></li></ul><p><span>La versión actual es de </span><strong><span>solo lectura</span></strong><span>.</span></p><p><span>No se encuentran implementadas operaciones públicas de creación, edición, eliminación, comentarios o reacciones.</span></p><h2><span>2. Evolución del diseño</span></h2><p><span>Durante Hito 1 se propuso una funcionalidad social que incluía publicaciones, comentarios y likes.</span></p><p><span>Sin embargo, el análisis del wireframe identificó que la pantalla mostraba principalmente tarjetas editoriales, sin acciones explícitas para crear contenido o interactuar con publicaciones.</span></p><p><span>Por esta razón, el contrato de Hito 3 se limita al recurso público:</span></p><pre><code><span>GET /posts</span></code></pre><p><span>Esta decisión evita incorporar funcionalidades que no forman parte del alcance implementado y mantiene el módulo alineado con la interfaz de referencia.</span></p><h2><span>3. Arquitectura Backend</span></h2><pre><code><span>Frontend React
      |
      | HTTP GET
      v
ComunidadController
      |
      v
ComunidadService
      |
      v
PostsRepository
      |
      v
Adaptador de persistencia TypeORM
      |
      v
MySQL 8.4</span></code></pre><h3><span>Componentes</span></h3>
Componente | Responsabilidad
-- | --
ComunidadController | Exponer el endpoint de publicaciones.
ComunidadService | Consultar las publicaciones disponibles.
PostsRepository | Definir el contrato de acceso a los datos.
Adaptador TypeORM | Recuperar publicaciones desde MySQL.
PostResponseDto | Definir la respuesta HTTP.

<p><strong><span>Total de operaciones HTTP: 1</span></strong></p><h2><span>16. Referencias técnicas</span></h2><ul><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend"><span>Repositorio StyleNow Backend</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop"><span>Rama develop</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/comunidad.controller.ts"><span>ComunidadController</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/services/comunidad.service.ts"><span>ComunidadService</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/repositorios/posts.repository.ts"><span>PostsRepository</span></a></p></li><li><p><a href="https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/post-response.dto.ts"><span>PostResponseDto</span></a></p></li></ul><div><hr></div><p><strong><span>Desarrollado por Grupo 1 — StyleNow</span></strong></p><p><strong><span>Estado Hito 3:</span></strong><span> módulo de contenido editorial de solo lectura, integrado con NestJS, TypeORM y MySQL, con contrato público documentado mediante Swagger.</span></p><!--EndFragment-->
</body>
</html># Comunidad — Servicios Backend StyleNow

**Proyecto:** StyleNow — Bootcamp Backend Universidad de Chile  
**Versión:** 0.3.0 — Hito 3  
**Tecnologías:** NestJS 11 · TypeORM · MySQL 8.4 · Swagger/OpenAPI  
**Estado:** Consulta pública de publicaciones implementada.

---

## 1. Objetivo

La sección **Comunidad** permite presentar publicaciones editoriales relacionadas con moda, tendencias, combinaciones de prendas e inspiración para los usuarios de StyleNow.

El Backend proporciona la información necesaria para que el Frontend muestre tarjetas de contenido de forma dinámica.

La implementación de Hito 3 contempla:

- Consultar publicaciones disponibles.
- Obtener títulos y descripciones.
- Obtener imágenes asociadas.
- Renderizar contenido desde el Frontend.
- Recuperar publicaciones mediante persistencia MySQL.

La versión actual es de **solo lectura**.

No se encuentran implementadas operaciones públicas de creación, edición, eliminación, comentarios o reacciones.

## 2. Evolución del diseño

Durante Hito 1 se propuso una funcionalidad social que incluía publicaciones, comentarios y likes.

Sin embargo, el análisis del wireframe identificó que la pantalla mostraba principalmente tarjetas editoriales, sin acciones explícitas para crear contenido o interactuar con publicaciones.

Por esta razón, el contrato de Hito 3 se limita al recurso público:

```http
GET /posts
```

Esta decisión evita incorporar funcionalidades que no forman parte del alcance implementado y mantiene el módulo alineado con la interfaz de referencia.

## 3. Arquitectura Backend

```text
Frontend React
      |
      | HTTP GET
      v
ComunidadController
      |
      v
ComunidadService
      |
      v
PostsRepository
      |
      v
Adaptador de persistencia TypeORM
      |
      v
MySQL 8.4
```

### Componentes

| Componente | Responsabilidad |
|---|---|
| `ComunidadController` | Exponer el endpoint de publicaciones. |
| `ComunidadService` | Consultar las publicaciones disponibles. |
| `PostsRepository` | Definir el contrato de acceso a los datos. |
| Adaptador TypeORM | Recuperar publicaciones desde MySQL. |
| `PostResponseDto` | Definir la respuesta HTTP. |

Esta separación permite mantener la responsabilidad de presentación fuera de la capa de persistencia.

## 4. Recurso Backend

**Ruta base:**

```text
/posts
```

**Controlador:**

```typescript
ComunidadController
```

**Servicio:**

```typescript
ComunidadService
```

**Contrato de repositorio:**

```typescript
PostsRepository
```

La versión actual no requiere controladores independientes para comentarios ni reacciones.

## 5. Operaciones HTTP implementadas

| Método | Endpoint | Función | Acceso |
|---|---|---|---|
| GET | `/posts` | Listar publicaciones editoriales. | Público |

**Total: 1 operación HTTP.**

La consulta no requiere JWT, ya que utiliza el decorador `@Publico()`.

### Operaciones del diseño inicial no implementadas

| Método | Endpoint | Estado |
|---|---|---|
| GET | `/posts/:id` | No implementado |
| POST | `/posts` | No implementado |
| PATCH | `/posts/:id` | No implementado |
| DELETE | `/posts/:id` | No implementado |
| GET | `/posts/:id/comentarios` | No implementado |
| POST | `/posts/:id/comentarios` | No implementado |
| POST | `/posts/:id/likes` | No implementado |
| DELETE | `/posts/:id/likes/:usuarioId` | No implementado |

Estas rutas no deben consumirse desde el Frontend mientras no se incorporen al contrato oficial.

## 6. ComunidadController

El controlador implementa el método:

```typescript
obtenerPosts()
```

Su responsabilidad es recibir la solicitud HTTP y delegar la operación al servicio.

### Endpoint

```http
GET /posts
```

### Respuesta

```text
HTTP 200 OK
```

**DTO de salida:**

```typescript
PostResponseDto[]
```

El controlador no contiene lógica para crear publicaciones, administrar usuarios o registrar reacciones.

## 7. ComunidadService

El servicio implementa:

```typescript
obtenerPosts()
```

Su función es solicitar el listado de publicaciones al repositorio y convertirlo a los DTO de respuesta.

### Flujo interno

```text
ComunidadService
       |
       v
PostsRepository.listar()
       |
       v
Publicacion[]
       |
       v
Mapeo a PostResponseDto[]
       |
       v
Respuesta al controlador
```

El acceso a los datos se realiza mediante el contrato `PostsRepository`.

La implementación mantiene separadas las responsabilidades del dominio y la persistencia.

## 8. PostResponseDto

El DTO define los campos disponibles para las tarjetas de Comunidad.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | number | Identificador de la publicación. |
| `titulo` | string | Título de la publicación. |
| `contenido` | string | Texto editorial. |
| `imagenUrl` | string | URL de la imagen asociada. |

### Ejemplo de respuesta

```json
[
  {
    "id": 1,
    "titulo": "Cómo combinar tus básicos de temporada",
    "contenido": "Tres combinaciones simples para renovar tu clóset sin comprar de más.",
    "imagenUrl": "https://cdn.stylenow.cl/comunidad/basicos-temporada.jpg"
  },
  {
    "id": 2,
    "titulo": "Inspiración para un look urbano",
    "contenido": "Ideas para combinar prendas cómodas en diferentes ocasiones.",
    "imagenUrl": "https://cdn.stylenow.cl/comunidad/look-urbano.jpg"
  }
]
```

*Ejemplo ilustrativo del contrato. Los registros y las direcciones de imágenes no representan necesariamente datos existentes.*

### Campos no incluidos

El contrato actual no contempla:

- `usuarioId`
- `autor`
- `fecha`
- `cantidadLikes`
- `cantidadComentarios`
- `comentarios`

Estos campos pertenecían al diseño conceptual inicial, pero no forman parte de `PostResponseDto` en la versión 0.3.0.

## 9. Persistencia MySQL

El módulo utiliza el contrato:

```typescript
export abstract class PostsRepository {
  abstract listar(): Promise<Publicacion[]>;
}
```

La implementación TypeORM consulta los datos persistidos en MySQL y los entrega a la capa de servicio.

### Responsabilidades de persistencia

- Recuperar las publicaciones disponibles.
- Mantener los identificadores del contenido.
- Entregar la información editorial.
- Proporcionar las referencias a las imágenes.

La capa de persistencia no está expuesta directamente al Frontend.

## 10. Flujo funcional

```text
Usuario
   |
   v
Accede a Comunidad
   |
   v
Frontend React
   |
   | GET /posts
   v
ComunidadController
   |
   v
ComunidadService
   |
   v
PostsRepository
   |
   v
TypeORM / MySQL
   |
   v
Listado de publicaciones
   |
   v
PostResponseDto[]
   |
   v
Frontend renderiza tarjetas
```

El Frontend es responsable de presentar las imágenes, títulos y textos recibidos.

## 11. Seguridad

El recurso `GET /posts` es público.

No se requiere inicio de sesión para consultar las publicaciones.

La versión actual no expone operaciones de escritura mediante este controlador, por lo que no permite modificar publicaciones a través de la API de Comunidad.

Los futuros endpoints de creación, modificación o eliminación deberán incorporar autenticación, autorización y validaciones adicionales.

## 12. Documentación Swagger

El endpoint se documenta mediante:

- `@ApiTags('comunidad')`
- `@ApiOperation()`
- `@ApiResponse()`
- `@Publico()`

La respuesta HTTP 200 utiliza el contrato:

```typescript
PostResponseDto[]
```

Swagger permite identificar la operación y consultar su estructura de respuesta.

## 13. Decisión de arquitectura

Se mantiene un único controlador para las publicaciones editoriales.

```text
ComunidadController
       |
       v
ComunidadService
       |
       v
PostsRepository
```

Esta implementación prioriza:

- Separación de responsabilidades.
- Reutilización del servicio.
- Contratos HTTP definidos.
- Persistencia mediante repositorio.
- Menor complejidad.
- Correspondencia con la interfaz original.

No se incorporan controladores o servicios para funcionalidades que todavía no existen en el producto.

## 14. Evolución futura

El diseño inicial de Hito 1 identificó posibles capacidades sociales que pueden incorporarse en versiones posteriores.

### Publicaciones de usuarios

- Crear publicaciones.
- Consultar detalle.
- Modificar contenido propio.
- Eliminar publicaciones.

### Comentarios

- Listar comentarios.
- Publicar comentarios.
- Validar la identidad del autor.
- Implementar moderación.

### Reacciones

- Registrar likes.
- Quitar likes.
- Evitar reacciones duplicadas.
- Consultar contadores.

### Seguridad y moderación

Una ampliación social requerirá:

- Autenticación JWT.
- Control de propiedad del contenido.
- Autorización por roles.
- Validación de archivos e imágenes.
- Protección contra contenido malicioso.
- Paginación y límites de consulta.
- Registro de eventos de moderación.

Estas funcionalidades constituyen **propuestas futuras, no capacidades implementadas en 0.3.0**.

## 15. Resumen del módulo

| Característica | Estado |
|---|---|
| Listado de publicaciones | Implementado |
| Consulta pública | Implementado |
| DTO de respuesta | Implementado |
| Persistencia MySQL mediante repositorio | Implementado |
| Integración HTTP para Frontend | Disponible |
| Consulta individual | No implementado |
| Crear publicaciones | No implementado |
| Editar publicaciones | No implementado |
| Eliminar publicaciones | No implementado |
| Comentarios | No implementado |
| Likes | No implementado |
| Moderación | No implementado |

**Total de operaciones HTTP: 1**

## 16. Referencias técnicas

- [[Repositorio StyleNow Backend](https://github.com/bootcamp-uchile-2026/grupo-1-backend)](https://github.com/bootcamp-uchile-2026/grupo-1-backend)
- [[Rama develop](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/tree/develop)
- [[ComunidadController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/comunidad.controller.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/comunidad.controller.ts)
- [[ComunidadService](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/services/comunidad.service.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/services/comunidad.service.ts)
- [[PostsRepository](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/repositorios/posts.repository.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/repositorios/posts.repository.ts)
- [[PostResponseDto](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/post-response.dto.ts)](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/dto/post-response.dto.ts)

---

**Desarrollado por Grupo 1 — StyleNow**

**Estado Hito 3:** módulo de contenido editorial de solo lectura, integrado con NestJS, TypeORM y MySQL, con contrato público documentado mediante Swagger.