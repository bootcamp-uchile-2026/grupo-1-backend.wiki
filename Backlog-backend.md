# Backlog Backend — StyleNow

## 1. Objetivo

Este backlog organiza las funcionalidades y tareas correspondientes exclusivamente al área **Backend** del proyecto StyleNow.

El Backend tiene como objetivo construir y evolucionar la API que soportará las funcionalidades principales del ecommerce, manteniendo contratos claros mediante Controllers, Services, DTO y documentación OpenAPI/Swagger.

---

## 2. Estados utilizados

| Estado | Significado |
|---|---|
| ✅ | Implementado / completado |
| 🟡 | Identificado para próximos Hitos |
| 🔵 | Requiere integración con otra funcionalidad o área |
| ⚪ | Pendiente de definición |

---

# 3. Hito 1 — Base de la API

## Configuración inicial

| Estado | Tarea | Prioridad |
|---|---|---|
| ✅ | Crear proyecto usando NestJS | Alta |
| ✅ | Publicar proyecto en repositorio Backend | Alta |
| ✅ | Configurar estructura inicial del proyecto | Alta |
| ✅ | Organizar proyecto mediante dominios | Alta |
| ✅ | Configurar `AppModule` | Alta |
| ✅ | Configurar ejecución de la aplicación | Alta |
| ✅ | Configurar OpenAPI / Swagger | Alta |
| ✅ | Definir flujo Git | Alta |

---

# 4. Organización Backend

| Estado | Tarea | Prioridad |
|---|---|---|
| ✅ | Crear carpeta `controllers` | Alta |
| ✅ | Crear carpeta `services` | Alta |
| ✅ | Crear carpeta `dto` | Alta |
| ✅ | Separar responsabilidades Controller / Service | Alta |
| ✅ | Organizar funcionalidades por dominio | Alta |
| ✅ | Eliminar archivos legacy fuera del alcance | Media |

---

# 5. Dominio Productos

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Consultar catálogo de productos | GET | `/productos` | Alta |
| ✅ | Consultar detalle de producto | GET | `/productos/:id` | Alta |
| ✅ | Buscar productos por texto | GET | `/productos?search=` | Alta |
| ✅ | Filtrar por categoría | GET | `/productos?categoria=` | Alta |
| ✅ | Filtrar por talla | GET | `/productos?talla=` | Alta |
| ✅ | Filtrar por color | GET | `/productos?color=` | Alta |
| ✅ | Filtrar por precio mínimo | GET | `/productos?precioMin=` | Media |
| ✅ | Filtrar por precio máximo | GET | `/productos?precioMax=` | Media |
| ✅ | Filtrar novedades | GET | `/productos?novedad=true` | Media |
| ✅ | Filtrar ofertas | GET | `/productos?oferta=true` | Media |
| ✅ | Ordenar productos | GET | `/productos?orden=` | Media |
| ✅ | Paginar productos | GET | `/productos?pagina=&limite=` | Alta |

---

# 6. Dominio Categorías

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Consultar categorías | GET | `/categorias` | Alta |
| ✅ | Consultar categorías destacadas | GET | `/categorias?destacada=true` | Media |

---

# 7. Dominio Colecciones

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Consultar colecciones | GET | `/colecciones` | Media |

---

# 8. Dominio Autenticación

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Registrar usuario | POST | `/auth/registro` | Alta |
| ✅ | Iniciar sesión | POST | `/auth/login` | Alta |
| ✅ | Cerrar sesión básico | POST | `/auth/logout` | Media |
| 🟡 | Persistir usuarios | — | — | Alta |
| 🟡 | Incorporar hash de contraseñas | — | — | Alta |
| 🟡 | Incorporar JWT | — | — | Alta |
| 🟡 | Incorporar Guards | — | — | Alta |
| 🟡 | Incorporar autorización por usuario | — | — | Alta |

---

# 9. Dominio Carrito

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Consultar carrito | GET | `/usuarios/:usuarioId/carrito` | Alta |
| ✅ | Agregar producto al carrito | POST | `/usuarios/:usuarioId/carrito/items` | Alta |
| ✅ | Actualizar cantidad | PATCH | `/usuarios/:usuarioId/carrito/items/:varianteId` | Alta |
| ✅ | Eliminar producto del carrito | DELETE | `/usuarios/:usuarioId/carrito/items/:varianteId` | Alta |
| 🟡 | Persistir carrito | — | — | Alta |
| 🟡 | Validar stock contra base de datos | — | — | Alta |
| 🟡 | Preparar carrito para checkout | — | — | Alta |

---

# 10. Dominio Favoritos

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Agregar producto a favoritos | POST | `/usuarios/:usuarioId/favoritos` | Media |
| 🟡 | Consultar favoritos | GET | Pendiente | Media |
| 🟡 | Eliminar favorito | DELETE | Pendiente | Media |
| 🟡 | Persistir favoritos | — | — | Media |
| 🟡 | Asociar favoritos al usuario autenticado | — | — | Media |

---

# 11. Dominio Comunidad

| Estado | Servicio / Funcionalidad | Método HTTP | Endpoint | Prioridad |
|---|---|---|---|---|
| ✅ | Consultar posts | GET | `/posts` | Media |
| 🟡 | Persistir posts | — | — | Baja |
| 🟡 | Crear posts si el producto lo requiere | POST | Pendiente | Baja |
| 🟡 | Comentarios si el producto lo requiere | — | Pendiente | Baja |
| 🟡 | Likes si el producto lo requiere | — | Pendiente | Baja |

> Las operaciones de creación de posts, comentarios y likes no forman parte del contrato actual del Hito 1 porque no están soportadas directamente por los wireframes disponibles.

---
# 12. DTO de entrada

| Estado | DTO | Uso |
|---|---|---|
| ✅ | `FiltrarProductosDto` | Filtros del catálogo |
| ✅ | `RegistrarUsuarioDto` | Registro |
| ✅ | `LoginDto` | Inicio de sesión |
| ✅ | `AgregarItemCarritoDto` | Agregar producto |
| ✅ | `ActualizarCantidadDto` | Modificar cantidad |
| ✅ | `AgregarFavoritoDto` | Guardar favorito |

---

# 13. DTO de salida

| Estado | DTO | Uso |
|---|---|---|
| ✅ | `ProductoResponseDto` | Producto resumido |
| ✅ | `ProductosPaginadosResponseDto` | Listado paginado |
| ✅ | `ProductoDetalleResponseDto` | Ficha de producto |
| ✅ | `VarianteResponseDto` | Variantes |
| ✅ | `CategoriaResponseDto` | Categorías |
| ✅ | `ColeccionResponseDto` | Colecciones |
| ✅ | `UsuarioResponseDto` | Usuario |
| ✅ | `AuthResponseDto` | Respuesta de autenticación |
| ✅ | `MensajeResponseDto` | Mensajes generales |
| ✅ | `ItemCarritoResponseDto` | Ítem del carrito |
| ✅ | `CarritoResponseDto` | Carrito |
| ✅ | `FavoritoResponseDto` | Favoritos |
| ✅ | `PostResponseDto` | Comunidad |

---

# 14. Swagger / OpenAPI

| Estado | Tarea | Prioridad |
|---|---|---|
| ✅ | Configurar Swagger | Alta |
| ✅ | Documentar Controllers | Alta |
| ✅ | Documentar operaciones HTTP | Alta |
| ✅ | Documentar parámetros Path | Alta |
| ✅ | Documentar Query Parameters | Alta |
| ✅ | Documentar Request Body | Alta |
| ✅ | Documentar DTO de entrada | Alta |
| ✅ | Documentar DTO de salida | Alta |
| ✅ | Documentar códigos de respuesta | Alta |
| ✅ | Incorporar ejemplos | Media |

---

# 15. Calidad y validación

| Estado | Tarea | Resultado |
|---|---|---|
| ✅ | Ejecutar ESLint | PASS |
| ✅ | Compilar proyecto NestJS | PASS |
| ✅ | Ejecutar test e2e | PASS |
| ✅ | Validar ejecución Backend | PASS |
| ✅ | Validar Swagger | PASS |
| 🟡 | Ampliar cobertura de pruebas | Próximo Hito |
| 🟡 | Agregar pruebas unitarias por Service | Próximo Hito |
| 🟡 | Agregar e2e para principales endpoints | Próximo Hito |

---

# 16. Git y versionamiento

| Estado | Tarea |
|---|---|
| ✅ | Mantener rama `main` estable |
| ✅ | Utilizar rama `develop` |
| ✅ | Crear ramas `feature/*` |
| ✅ | Integrar mediante Pull Request |
| ✅ | Aplicar Code Review |
| ✅ | Crear `release/hito-1` |
| ✅ | Integrar release mediante PR |
| ✅ | Crear tag `hito-1` |

Flujo utilizado:

```text
feature/*
    ↓
Pull Request
    ↓
develop
    ↓
release/hito-X
    ↓
Pull Request
    ↓
main
    ↓
tag hito-X
```

---

# 17. Persistencia — Próximos Hitos

| Estado | Tarea | Prioridad |
|---|---|---|
| 🟡 | Definir tecnología de base de datos | Alta |
| 🟡 | Configurar conexión a base de datos | Alta |
| 🟡 | Modelar entidades | Alta |
| 🟡 | Persistir productos | Alta |
| 🟡 | Persistir variantes | Alta |
| 🟡 | Persistir categorías | Alta |
| 🟡 | Persistir colecciones | Media |
| 🟡 | Persistir usuarios | Alta |
| 🟡 | Persistir carrito | Alta |
| 🟡 | Persistir favoritos | Media |
| 🟡 | Persistir pedidos | Alta |

---

# 18. Mi Cuenta — Próximos Hitos

| Estado | Funcionalidad | Prioridad |
|---|---|---|
| 🟡 | Consultar datos personales | Alta |
| 🟡 | Actualizar datos personales | Alta |
| 🟡 | Consultar pedidos | Alta |
| 🟡 | Consultar detalle de pedido | Alta |
| 🟡 | Consultar seguimiento | Media |
| 🟡 | Gestionar medios de pago según alcance | Media |

---

# 19. Checkout y pedidos — Próximos Hitos

| Estado | Funcionalidad | Prioridad |
|---|---|---|
| 🟡 | Crear pedido desde carrito | Alta |
| 🟡 | Calcular total definitivo | Alta |
| 🟡 | Registrar dirección de despacho | Alta |
| 🟡 | Registrar estado del pedido | Alta |
| 🟡 | Consultar historial de pedidos | Alta |
| 🟡 | Integración de pago según alcance | Alta |
| 🟡 | Seguimiento de pedido | Media |

---

# 20. Resumen Backend

## Completado en Hito 1

```text
✅ NestJS
✅ Estructura por dominios
✅ Controllers
✅ Services
✅ DTO entrada
✅ DTO salida
✅ Productos
✅ Categorías
✅ Colecciones
✅ Auth básico
✅ Carrito
✅ Favoritos básico
✅ Comunidad consulta
✅ Swagger/OpenAPI
✅ Datos en memoria
✅ Git Flow
✅ QA
✅ Release
✅ Tag hito-1
```

## Evolución próxima

```text
🟡 Base de datos
🟡 Persistencia
🟡 Seguridad real
🟡 JWT
🟡 Guards
🟡 Hash de contraseñas
🟡 Pedidos
🟡 Checkout
🟡 Mi Cuenta
🟡 Mayor cobertura de pruebas
```

---

# 21. Resultado del Hito 1

El Backend finaliza el Hito 1 con una base de API:

- Ejecutable.
- Organizada.
- Documentada.
- Probada.
- Versionada.
- Preparada para continuar con persistencia e integración.

Versión oficial:

```text
Tag: hito-1
Commit: f787a1cde3f4aa2faaa26809bffa740ddd4be105
```