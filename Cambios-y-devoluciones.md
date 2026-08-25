# Cambios y Devoluciones — Backend

## Evidencia funcional

La sección Ayuda contiene navegación hacia:

- Cambios y Devoluciones
- Envíos
- Preguntas Frecuentes
- Contacto

La pantalla específica de Cambios y Devoluciones presenta:

- Título
- Banner informativo
- Contenido textual
- Acceso a Envíos
- Acceso a Preguntas Frecuentes
- Acceso a Contacto

---

## Naturaleza de la pantalla

Actualmente corresponde a una página principalmente:

```text
INFORMATIVA
```

No se observa un formulario para:

- solicitar devolución;
- seleccionar una compra;
- seleccionar un producto;
- indicar motivo;
- confirmar devolución;
- consultar estado de devolución.

---

## Decisión Backend

No se implementa en Hito 1 un:

```text
DevolucionesController
```

ni operaciones:

```http
POST /devoluciones
PATCH /devoluciones/:id
DELETE /devoluciones/:id
```