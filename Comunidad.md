# Comunidad — Backend

## Objetivo

La sección Comunidad permite a los usuarios interactuar con contenido relacionado con StyleNow.

El wireframe inicial permite identificar la visualización de publicaciones y contenido editorial.

Sin embargo, Backend define además las operaciones mínimas necesarias para que Comunidad pueda evolucionar hacia una funcionalidad interactiva.

---

## Fuente funcional

La definición inicial utiliza:

```text
Wireframe Comunidad
        +
Sitemap StyleNow
        +
Requerimientos Hito 1
        +
Análisis funcional Backend
```

El resultado corresponde a un:

```text
INITIAL BACKEND CONTRACT
```

que podrá ser refinado junto a UX/UI y Frontend durante Hito 2.

---

# Recurso

Se utiliza:

```text
posts
```

mediante:

```text
ComunidadController
ComunidadService
```

No se crean Controllers separados para comentarios o likes durante esta etapa.

---

# Operaciones HTTP

| Método | Endpoint | Función |
|---|---|---|
| GET | `/posts` | Listar publicaciones |
| GET | `/posts/:id` | Consultar una publicación |
| POST | `/posts` | Crear publicación |
| PATCH | `/posts/:id` | Editar publicación |
| DELETE | `/posts/:id` | Eliminar publicación |
| GET | `/posts/:id/comentarios` | Consultar comentarios |
| POST | `/posts/:id/comentarios` | Crear comentario |
| POST | `/posts/:id/likes` | Dar like |
| DELETE | `/posts/:id/likes/:usuarioId` | Quitar like |

---

# ComunidadController

El Controller expone inicialmente:

```text
obtenerPosts()
obtenerPostPorId()
crearPost()
actualizarPost()
eliminarPost()
obtenerComentarios()
crearComentario()
darLike()
quitarLike()
```

Su responsabilidad durante Hito 1 es definir el contrato HTTP.

No contiene lógica de negocio.

---

# ComunidadService

El Service define las operaciones que posteriormente contendrán la lógica del dominio:

```text
obtenerPosts()
obtenerPostPorId(id)
crearPost(dto)
actualizarPost(id, dto)
eliminarPost(id)
obtenerComentarios(postId)
crearComentario(postId, dto)
darLike(postId, dto)
quitarLike(postId, usuarioId)
```

Durante esta etapa se mantiene únicamente la estructura necesaria.

---

# DTOs de entrada

## CrearPostDto

Contrato inicial:

```text
titulo
contenido
imagenUrl
usuarioId
```

---

## ActualizarPostDto

Contrato inicial:

```text
titulo?
contenido?
imagenUrl?
```

---

## CrearComentarioDto

```text
usuarioId
contenido
```

---

## DarLikeDto

```text
usuarioId
```

---

# DTOs de salida

## PostResponseDto

Representa una publicación resumida.

Contrato inicial:

```text
id
titulo
contenido
imagenUrl
usuarioId
autor
fecha
cantidadLikes
cantidadComentarios
```

---

## PostDetalleResponseDto

Representa el detalle de una publicación.

Incluye la información de:

```text
PostResponseDto
+
comentarios
```

---

## ComentarioResponseDto

Contrato inicial:

```text
id
postId
usuarioId
autor
contenido
fecha
```

---

## LikeResponseDto

Contrato inicial:

```text
postId
usuarioId
totalLikes
```

---

# Flujo básico

```text
Usuario
   ↓
Frontend Comunidad
   ↓
HTTP
   ↓
ComunidadController
   ↓
ComunidadService
   ↓
DTO Response
   ↓
Frontend
```

---

# Ejemplo — Crear publicación

```http
POST /posts
```

Request:

```json
{
  "titulo": "Look para primavera",
  "contenido": "Mi combinación para esta temporada",
  "imagenUrl": "look-primavera.jpg",
  "usuarioId": 10
}
```

---

# Ejemplo — Comentar

```http
POST /posts/15/comentarios
```

Request:

```json
{
  "usuarioId": 25,
  "contenido": "Me gustó esta combinación"
}
```

---

# Ejemplo — Like

```http
POST /posts/15/likes
```

Request:

```json
{
  "usuarioId": 25
}
```

Para quitarlo:

```http
DELETE /posts/15/likes/25
```

---

# Alcance Hito 1

Se define:

- contrato HTTP;
- Controller;
- Service;
- DTOs;
- Swagger.

No se implementa todavía:

- persistencia;
- autenticación;
- autorización;
- validación de propietario;
- prevención de likes duplicados;
- almacenamiento real de comentarios;
- moderación;
- notificaciones.

---

# Evolución Hito 2

UX/UI y Frontend podrán definir posteriormente aspectos como:

- formulario definitivo de publicación;
- interacción visual de likes;
- edición de publicaciones;
- visualización de comentarios;
- carga de imágenes;
- perfiles;
- moderación.

Los DTOs y contratos podrán ajustarse en función de estas decisiones.