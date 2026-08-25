# Comunidad — Backend

## Objetivo

La sección Comunidad presenta contenido visual y editorial relacionado con StyleNow.

---

## Evidencia del wireframe

La pantalla contiene:

- Contenido destacado
- Imagen principal
- Tres bloques o publicaciones
- Imágenes
- Texto descriptivo
- Banner inferior

---

## Operación de consulta

La pantalla necesita obtener contenido para mostrar al usuario.

```http
GET /posts
```

Controller:

```text
ComunidadController
```

Service:

```text
ComunidadService
```

DTO de salida:

```text
PostResponseDto
```

---

## Alcance actual

El wireframe analizado no muestra acciones explícitas para:

```text
Crear publicación
Editar publicación
Eliminar publicación
Comentar
Dar like
```

Por lo tanto, estas operaciones no se consideran requerimientos confirmados únicamente a partir de esta pantalla.

Si posteriormente las historias de usuario o el Sitemap establecen estas acciones, se incorporarán al contrato HTTP correspondiente.

---

## Principio aplicado

No se crea un CRUD completo simplemente porque existe el recurso `post`.

Los métodos HTTP se incorporan cuando existe una necesidad funcional identificada.