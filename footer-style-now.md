# Footer — Servicios Backend

## 1. Objetivo

El **Footer** es un componente global reutilizado por las diferentes páginas de StyleNow.

Contiene información institucional, redes sociales, enlaces de ayuda y navegación secundaria.

---

# 2. Funcionalidades

El Footer contempla:

```text
Footer
│
├── Logo
├── Redes sociales
│   ├── Instagram
│   ├── Facebook
│   └── Otras redes
│
├── Ayuda
│   ├── Envíos
│   ├── Cambios y devoluciones
│   ├── Preguntas frecuentes
│   └── Contacto
│
└── Volver arriba
```

---

# 3. Controller utilizado

Si el contenido del Footer será administrable desde Backend se propone:

```text
ConfiguracionController
```

Ruta base:

```http
/configuracion
```

---

# 4. Servicio HTTP

| Método | Endpoint | Controller | Función |
|---|---|---|---|
| GET | `/configuracion/footer` | `ConfiguracionController` | Obtener configuración global del Footer |

---

# 5. Obtener configuración del Footer

```http
GET /configuracion/footer
```

Permite obtener información administrable como:

```text
logo
redesSociales
linksAyuda
copyright
```

### DTO de salida

```text
FooterResponseDto
```

---

# 6. Estructura esperada

```text
FooterResponseDto
│
├── logoUrl
├── redesSociales[]
│   ├── nombre
│   ├── icono
│   └── url
│
├── enlacesAyuda[]
│   ├── nombre
│   └── url
│
└── copyright
```

---

# 7. Elementos que no requieren Backend

Las acciones puramente de navegación no necesitan endpoints independientes.

Ejemplos:

```text
Volver arriba
Abrir enlace
Navegar a Ayuda
Navegar a Contacto
```

El Frontend puede resolver estas acciones.

---

# 8. DTO utilizado

## DTO de salida

```text
FooterResponseDto
```

---

# 9. Resumen

```text
ConfiguracionController → 1 operación HTTP
```

Total:

```text
1 operación HTTP principal
```

---

# 10. Flujo Backend

```text
FOOTER
│
└── Configuración
    │
    └── GET /configuracion/footer
        │
        ├── Logo
        ├── Redes sociales
        └── Enlaces de ayuda
```

---

# 11. Decisión de arquitectura

No se crean endpoints independientes como:

```text
GET /instagram
GET /facebook
GET /volver-arriba
GET /link-ayuda
```

Las redes sociales son URLs configurables y las acciones de navegación corresponden al Frontend.