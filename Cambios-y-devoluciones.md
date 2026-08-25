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

porque el wireframe actual no demuestra esas operaciones.

---

## Contenido de ayuda

Si el contenido informativo se obtiene desde Backend, puede modelarse posteriormente mediante un recurso común de ayuda.

Sin embargo, no se crean endpoints adicionales mientras este comportamiento no esté requerido por el alcance del Hito.

---

## Conclusión

La existencia de una página en Frontend no implica automáticamente la existencia de un Controller.

```text
Página Frontend ≠ Recurso Backend
```

El Backend se diseña a partir de las operaciones y datos que necesita consumir la interfaz.