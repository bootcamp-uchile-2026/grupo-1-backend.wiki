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