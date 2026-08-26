# Cambios y Devoluciones — Backend

## Objetivo

La sección Cambios y Devoluciones comienza en los wireframes como una página principalmente informativa.

Sin embargo, Backend identifica desde Hito 1 los servicios mínimos necesarios para soportar posteriormente un flujo funcional de cambios y devoluciones.

---

## Criterio de diseño

La definición utiliza:

```text
Wireframe
    +
Sitemap
    +
Requerimientos
    +
Necesidad funcional Backend
```

El resultado se considera:

```text
INITIAL BACKEND CONTRACT
```

El flujo UX definitivo será refinado durante Hito 2.

---

# Necesidades funcionales identificadas

Una funcionalidad de cambios y devoluciones necesita poder:

1. solicitar una devolución o cambio;
2. identificar al usuario;
3. identificar una compra;
4. identificar el producto;
5. identificar su variante;
6. indicar el tipo de solicitud;
7. indicar el motivo;
8. indicar cantidad;
9. agregar información adicional;
10. consultar la solicitud;
11. modificarla;
12. cancelarla;
13. consultar su estado.

---

# Recurso Backend

Se crea:

```text
DevolucionesController
DevolucionesService
```

Ruta principal:

```text
/devoluciones
```

---

# Operaciones HTTP

| Método | Endpoint | Función |
|---|---|---|
| POST | `/devoluciones` | Crear solicitud |
| GET | `/usuarios/:usuarioId/devoluciones` | Listar solicitudes del usuario |
| GET | `/devoluciones/:id` | Consultar solicitud |
| PATCH | `/devoluciones/:id` | Modificar solicitud |
| DELETE | `/devoluciones/:id` | Cancelar/eliminar solicitud |
| GET | `/devoluciones/:id/estado` | Consultar estado |

---

# DevolucionesController

Métodos iniciales:

```text
crearSolicitud()
obtenerSolicitudesUsuario()
obtenerSolicitudPorId()
actualizarSolicitud()
eliminarSolicitud()
obtenerEstado()
```

El Controller se encarga de exponer las operaciones HTTP.

---

# DevolucionesService

Estructura inicial:

```text
crearSolicitud(dto)
obtenerSolicitudesUsuario(usuarioId)
obtenerSolicitudPorId(id)
actualizarSolicitud(id, dto)
eliminarSolicitud(id)
obtenerEstado(id)
```

Durante Hito 1 no se implementa todavía la lógica real del proceso.

---

# CrearDevolucionDto

Contrato inicial:

```text
usuarioId
pedidoId
productoId
varianteId
tipoSolicitud
motivo
cantidad
comentario?
```

---

## Razón de los identificadores

### usuarioId

Identifica al usuario que realiza la solicitud.

### pedidoId

Relaciona la devolución con una compra.

### productoId

Identifica el producto involucrado.

### varianteId

Identifica exactamente la combinación adquirida.

Por ejemplo:

```text
Vestido Lino
+
Beige
+
M
```

debe poder diferenciarse de:

```text
Vestido Lino
+
Beige
+
L
```

---

# ActualizarDevolucionDto

Contrato inicial:

```text
tipoSolicitud?
motivo?
cantidad?
comentario?
```

Permite modificar parcialmente una solicitud mediante:

```http
PATCH /devoluciones/:id
```

---

# DevolucionResponseDto

Contrato inicial:

```text
id
usuarioId
pedidoId
productoId
varianteId
tipoSolicitud
motivo
cantidad
comentario?
estado
fechaSolicitud
```

---

# EstadoDevolucionResponseDto

Contrato inicial:

```text
id
estado
```

Permite responder:

```http
GET /devoluciones/:id/estado
```

---

# Flujo conceptual

```text
Usuario
   ↓
Selecciona compra
   ↓
Selecciona producto
   ↓
Selecciona motivo
   ↓
Solicita cambio/devolución
   ↓
POST /devoluciones
   ↓
DevolucionesController
   ↓
DevolucionesService
```

Posteriormente:

```text
Usuario
   ↓
Consulta solicitud
   ↓
GET /devoluciones/:id
```

o:

```text
GET /devoluciones/:id/estado
```

---

# Ejemplo conceptual

```http
POST /devoluciones
```

```json
{
  "usuarioId": 15,
  "pedidoId": 120,
  "productoId": 45,
  "varianteId": 92,
  "tipoSolicitud": "devolucion",
  "motivo": "talla",
  "cantidad": 1,
  "comentario": "Necesito cambiar el producto por otra talla"
}
```

---
