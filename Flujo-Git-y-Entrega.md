# Flujo Git y Entrega — Hito 1 Backend StyleNow

## 1. Objetivo

Este documento registra el flujo de trabajo Git utilizado durante el desarrollo, integración, validación y cierre del **Hito 1 del Backend de StyleNow**.

El objetivo del flujo utilizado fue mantener una separación clara entre:

- Desarrollo de funcionalidades.
- Integración de cambios.
- Revisión mediante Pull Requests.
- Preparación de la entrega.
- Versión estable del proyecto.
- Identificación de la entrega mediante tags.
- Trazabilidad de commits y versiones.

**Repositorio Backend:**

`bootcamp-uchile-2026/grupo-1-backend`

---

## 2. Estrategia Git utilizada

Para el Hito 1 se utilizó un flujo basado en **GitHub Flow adaptado**, incorporando una rama permanente de integración `develop` y una rama temporal de release para preparar cada entrega.

El flujo general utilizado fue:

```text
feature/*
    │
    │ Pull Request
    ▼
develop
    │
    │ Preparación de entrega
    ▼
release/hito-1
    │
    │ Pull Request
    ▼
main
    │
    │ Creación de versión
    ▼
tag hito-1
```

### Responsabilidad de cada rama

| Rama | Propósito |
|---|---|
| `main` | Contiene las versiones estables y entregables del proyecto |
| `develop` | Integra las funcionalidades aprobadas durante el desarrollo |
| `feature/*` | Desarrollo de una funcionalidad u objetivo específico |
| `release/*` | Preparación, validación y estabilización de una entrega |

La rama `main` no fue utilizada para realizar desarrollo directo.

Los cambios ingresaron mediante Pull Requests previamente revisados y aprobados.

---

# 3. Flujo aplicado durante el Hito 1

El flujo realizado durante este Hito fue:

```text
develop
   │
   ▼
feature/hito1-contratos-api
   │
   │ PR #4
   ▼
develop
   │
   ▼
release/hito-1
   │
   │ PR #5
   ▼
main
   │
   ▼
hito-1
```

De esta forma se separó:

1. Desarrollo.
2. Integración.
3. Preparación de entrega.
4. Versión estable.
5. Versión etiquetada para evaluación.

---

# 4. Rama `main`

`main` representa la versión estable del Backend.

No se realizaron desarrollos directamente sobre esta rama.

## Estado inicial relevante

Al comenzar el flujo del Hito 1, el commit base de `main` era:

```text
87f1a40
chore: inicializar repositorio del taller
```

## Estado final

Después de integrar la release correspondiente al Hito 1, `main` quedó en:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105

release: entrega Hito 1 (#5)
```

Este commit representa la versión estable utilizada para generar el tag de entrega.

---

# 5. Rama `develop`

`develop` fue utilizada como rama de integración.

Las funcionalidades desarrolladas en ramas `feature/*` ingresaron a `develop` mediante Pull Request.

Antes de iniciar nuevos trabajos se utilizó:

```bash
git switch develop
git pull origin develop
```

Esto permitió asegurar que cada nueva rama comenzara desde la última versión integrada.

## Integración previa del Hito 1

Uno de los commits relevantes existentes en `develop` fue:

```text
544ae33

creacion de controoler, services, dto y decoradores swagger de home,
comunidad, cambio y dev y ficha product (#3)
```

Posteriormente se integró la implementación definitiva de los contratos API.

El estado resultante de `develop` fue:

```text
4a5093c112ff98e788b07bd8e005225e1a9e0968

feat: implementar contratos api del hito 1 (#4)
```

---

# 6. Rama `feature/hito1-contratos-api`

Para implementar y reorganizar los contratos API correspondientes al Hito 1 se utilizó:

```text
feature/hito1-contratos-api
```

La rama fue creada desde `develop`.

```bash
git switch develop
git pull origin develop

git switch -c feature/hito1-contratos-api
```

## Trabajo realizado

En esta rama se realizaron, entre otros, los siguientes cambios:

- Organización de Controllers en `src/controllers`.
- Organización de Services en `src/services`.
- Implementación de servicios básicos utilizando datos en memoria.
- Creación y actualización de DTO de entrada.
- Creación y actualización de DTO de salida.
- Incorporación de documentación mediante Swagger.
- Implementación de contratos HTTP para Productos.
- Implementación de contratos HTTP para Categorías.
- Implementación de contratos HTTP para Colecciones.
- Implementación de contratos HTTP para Autenticación.
- Implementación de contratos HTTP para Carrito.
- Implementación de contratos HTTP para Favoritos.
- Implementación de contratos HTTP para Comunidad.
- Eliminación de archivos legacy.
- Eliminación de Services vacíos anteriores.
- Actualización de `AppModule`.
- Actualización de configuración Swagger en `main.ts`.
- Actualización de pruebas e2e.

---

# 7. Estructura Backend resultante

Después de la reorganización realizada durante el Hito 1, la estructura principal quedó:

```text
src/
│
├── controllers/
│   ├── auth.controller.ts
│   ├── carrito.controller.ts
│   ├── categorias.controller.ts
│   ├── colecciones.controller.ts
│   ├── comunidad.controller.ts
│   ├── favoritos.controller.ts
│   └── productos.controller.ts
│
├── services/
│   ├── auth.service.ts
│   ├── carrito.service.ts
│   ├── categorias.service.ts
│   ├── colecciones.service.ts
│   ├── comunidad.service.ts
│   ├── favoritos.service.ts
│   └── productos.service.ts
│
├── dto/
│   ├── actualizar-cantidad.dto.ts
│   ├── agregar-favorito.dto.ts
│   ├── agregar-item-carrito.dto.ts
│   ├── auth-response.dto.ts
│   ├── carrito-response.dto.ts
│   ├── categoria-response.dto.ts
│   ├── coleccion-response.dto.ts
│   ├── favorito-response.dto.ts
│   ├── filtrar-productos.dto.ts
│   ├── item-carrito-response.dto.ts
│   ├── login.dto.ts
│   ├── mensaje-response.dto.ts
│   ├── post-response.dto.ts
│   ├── producto-detalle-response.dto.ts
│   ├── producto-response.dto.ts
│   ├── productos-paginados-response.dto.ts
│   ├── registrar-usuario.dto.ts
│   ├── usuario-response.dto.ts
│   └── variante-response.dto.ts
│
├── app.module.ts
└── main.ts
```

La estructura mantiene separados:

```text
Controller
    ↓
Service
    ↓
Datos en memoria
```

y utiliza DTO para definir los contratos de entrada y salida.

---

# 8. Controllers y operaciones HTTP

Durante el Hito 1 se implementaron **7 Controllers principales**.

Es importante señalar que:

> **Un Controller no representa una única operación HTTP.**

Cada Controller puede contener múltiples endpoints y operaciones HTTP.

Los Controllers implementados fueron:

```text
ProductosController
AuthController
CarritoController
CategoriasController
ColeccionesController
FavoritosController
ComunidadController
```

## Operaciones HTTP principales

### Productos

```http
GET /productos
GET /productos/:id
```

El endpoint general de productos permite además filtros mediante query parameters.

Entre ellos:

```text
search
categoria
talla
color
precioMin
precioMax
novedad
oferta
orden
pagina
limite
```

---

### Autenticación

```http
POST /auth/registro
POST /auth/login
POST /auth/logout
```

---

### Carrito

```http
GET    /usuarios/:usuarioId/carrito
POST   /usuarios/:usuarioId/carrito/items
PATCH  /usuarios/:usuarioId/carrito/items/:varianteId
DELETE /usuarios/:usuarioId/carrito/items/:varianteId
```

---

### Categorías

```http
GET /categorias
```

Admite el filtro:

```text
?destacada=true
```

---

### Colecciones

```http
GET /colecciones
```

---

### Favoritos

```http
POST /usuarios/:usuarioId/favoritos
```

---

### Comunidad

```http
GET /posts
```

---

# 9. Alcance académico del Hito 1

El Backend fue desarrollado respetando el alcance correspondiente al Hito 1.

La implementación utiliza:

- NestJS.
- Controllers.
- Services.
- DTO de entrada.
- DTO de salida.
- Swagger.
- Datos almacenados temporalmente en memoria.
- Operaciones HTTP REST.

Para este Hito no se incorporaron tecnologías correspondientes a etapas posteriores.

Por lo tanto, la versión `hito-1` se mantiene:

```text
Sin Base de Datos
Sin ORM
Sin JWT
Sin Guards
Sin hash de contraseñas
Sin persistencia permanente
```

La incorporación de estas tecnologías corresponde a futuras etapas del proyecto.

---

# 10. Commit de implementación

Una vez completada y validada la implementación se realizó el commit:

```text
42328764b64a230a3ed2f2802479cfbc0133ee7f
```

Mensaje:

```text
feat: implementar contratos api del hito 1
```

Autor:

```text
franarbethtech <serviciosbrito@gmail.com>
```

La rama fue posteriormente publicada en GitHub:

```bash
git push -u origin feature/hito1-contratos-api
```

---

# 11. Pull Request #4 — Integración hacia `develop`

Se creó el Pull Request:

```text
PR #4
```

Flujo:

```text
feature/hito1-contratos-api
              │
              │ Pull Request #4
              ▼
           develop
```

Título:

```text
feat: implementar contratos API del Hito 1
```

## Revisión

La protección configurada sobre la rama requirió la aprobación de otro integrante con permisos sobre el repositorio.

El proceso fue:

```text
Feature terminada
       ↓
Pull Request
       ↓
Code Review
       ↓
Approval
       ↓
Merge
       ↓
develop
```

Después de la aprobación se realizó la integración.

## Commit resultante

El merge produjo:

```text
4a5093c112ff98e788b07bd8e005225e1a9e0968
```

Mensaje:

```text
feat: implementar contratos api del hito 1 (#4)
```

Posteriormente se sincronizó el entorno local:

```bash
git switch develop
git pull origin develop
git status
```

Resultado:

```text
On branch develop
Your branch is up to date with 'origin/develop'.

nothing to commit, working tree clean
```

---

# 12. Preparación de la Release

Después de integrar y validar las funcionalidades en `develop`, se preparó la versión candidata del Hito 1.

Se utilizó:

```text
release/hito-1
```

La rama fue creada desde el último estado aprobado de `develop`.

```bash
git switch develop
git pull origin develop

git switch -c release/hito-1
git push -u origin release/hito-1
```

El propósito de esta rama fue preparar una versión estable antes de incorporarla a `main`.

Durante esta etapa no se incorporaron nuevas funcionalidades.

El objetivo fue:

- congelar el alcance del Hito;
- ejecutar validaciones;
- detectar problemas antes de la entrega;
- preparar la versión candidata;
- mantener `main` únicamente con versiones estables.

---

# 13. Validaciones de la Release

Antes de cerrar la entrega se ejecutaron las validaciones principales del proyecto.

```bash
npm run lint
npm run build
npm run test:e2e
```

## Resultado

```text
Lint       PASS
Build      PASS
E2E        PASS
```

Resultado de la prueba e2e:

```text
PASS test/app.e2e-spec.ts

StyleNow API (e2e)
√ /productos (GET)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
```

También se verificó el estado del repositorio:

```bash
git status
```

Resultado:

```text
nothing to commit, working tree clean
```

---

# 14. Pull Request #5 — Release hacia `main`

Después de validar la release se realizó el Pull Request final:

```text
PR #5
```

Flujo:

```text
release/hito-1
      │
      │ Pull Request #5
      ▼
     main
```

Título:

```text
release: entrega Hito 1
```

Una vez revisado y aprobado, el contenido de la release fue integrado a `main`.

---

# 15. Commit final del Hito 1

El merge del Pull Request #5 generó el commit:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

Versión corta:

```text
f787a1c
```

Mensaje:

```text
release: entrega Hito 1 (#5)
```

Este commit representa la versión definitiva del Backend correspondiente al Hito 1.

---

# 16. Estado final de `main`

Después del merge se actualizó el repositorio local:

```bash
git switch main
git pull origin main
git status
git log -5 --oneline
```

El resultado fue:

```text
f787a1c (HEAD -> main, origin/main, origin/HEAD)
release: entrega Hito 1 (#5)

87f1a40
chore: inicializar repositorio del taller
```

El working tree quedó limpio:

```text
On branch main
nothing to commit, working tree clean
```

---

# 17. QA final sobre `main`

Antes de crear el tag se realizaron nuevamente todas las validaciones directamente sobre la versión final de `main`.

```bash
npm run lint
npm run build
npm run test:e2e
```

Resultado:

```text
npm run lint       PASS
npm run build      PASS
npm run test:e2e   PASS
```

Resultado e2e:

```text
PASS test/app.e2e-spec.ts

StyleNow API (e2e)
√ /productos (GET)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
```

De esta manera el tag no fue creado hasta confirmar que la versión integrada en `main` compilaba y superaba las validaciones.

---

# 18. Verificación previa de Tags

Antes de crear el tag se comprobó que `hito-1` no existiera previamente.

```bash
git tag -l "hito-1"
git ls-remote --tags origin
```

Al no existir resultados para `hito-1`, se procedió con su creación.

---

# 19. Creación del Tag `hito-1`

Para identificar formalmente la entrega se utilizó un **Annotated Tag**.

Comando utilizado:

```bash
git tag -a hito-1 -m "Entrega Hito 1 - StyleNow Backend"
```

## Información del tag

Nombre:

```text
hito-1
```

Tipo:

```text
Annotated Tag
```

Mensaje:

```text
Entrega Hito 1 - StyleNow Backend
```

Tagger:

```text
franarbethtech <serviciosbrito@gmail.com>
```

---

# 20. Verificación del commit asociado al Tag

Antes de publicar el tag se verificó que este apuntara exactamente al mismo commit que `HEAD` de `main`.

Se utilizaron:

```bash
git show hito-1 --no-patch

git rev-parse HEAD

git rev-list -n 1 hito-1
```

Resultado para `HEAD`:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

Resultado para `hito-1`:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

Por lo tanto:

```text
HEAD main == commit hito-1
```

El tag fue creado exactamente sobre la versión final entregada.

---

# 21. Publicación del Tag

Después de verificarlo se publicó el tag en GitHub:

```bash
git push origin hito-1
```

Resultado:

```text
[new tag] hito-1 -> hito-1
```

De esta forma el tag quedó disponible en el repositorio remoto para identificar la entrega del Hito 1.

---

# 22. Annotated Tag y SHA del objeto Git

Los tags anotados generan un objeto Git propio.

Por esta razón existen dos identificadores relacionados con la entrega.

## Objeto Tag

```text
55f5b85f5fd9061b3d3379a8a763b9d68336f1c5
```

Este SHA corresponde al objeto interno del **Annotated Tag**.

## Commit objetivo

El tag apunta al commit:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

La relación es:

```text
Annotated Tag
55f5b85f5fd9061b3d3379a8a763b9d68336f1c5
                    │
                    ▼
             tag: hito-1
                    │
                    ▼
Commit Hito 1
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

Por esta razón el SHA del objeto tag puede ser diferente al SHA del commit.

---

# 23. IDs Git relevantes del Hito 1

| Elemento | SHA / ID | Descripción |
|---|---|---|
| Inicio del repositorio | `87f1a40` | Inicialización del proyecto |
| Integración previa | `544ae33` | Controllers, Services, DTO y Swagger inicial |
| Commit Feature | `42328764b64a230a3ed2f2802479cfbc0133ee7f` | Implementación de contratos API |
| Pull Request Feature | `#4` | `feature/hito1-contratos-api` → `develop` |
| Merge PR #4 | `4a5093c112ff98e788b07bd8e005225e1a9e0968` | Integración del Hito 1 en `develop` |
| Rama Release | `release/hito-1` | Preparación de la entrega |
| Pull Request Release | `#5` | `release/hito-1` → `main` |
| Commit final | `f787a1cde3f4aa2faaa26809bffa740ddd4be105` | Versión estable del Hito 1 |
| Tag | `hito-1` | Identificador oficial de la entrega |
| Objeto Annotated Tag | `55f5b85f5fd9061b3d3379a8a763b9d68336f1c5` | Objeto interno Git correspondiente al tag |

---

# 24. Diagrama completo del Hito 1

```text
┌─────────────────────────────────────┐
│               MAIN                  │
│                                     │
│  87f1a40                            │
│  Inicialización del repositorio     │
└──────────────────┬──────────────────┘
                   │
                   │ trabajo inicial
                   ▼
┌─────────────────────────────────────┐
│              DEVELOP                │
│                                     │
│  544ae33                            │
│  Integración previa                 │
└──────────────────┬──────────────────┘
                   │
                   │ crear feature
                   ▼
┌─────────────────────────────────────┐
│   feature/hito1-contratos-api       │
│                                     │
│   4232876                           │
│   Contratos API Hito 1              │
└──────────────────┬──────────────────┘
                   │
                   │ PR #4
                   │ Review
                   │ Approval
                   ▼
┌─────────────────────────────────────┐
│              DEVELOP                │
│                                     │
│   4a5093c                           │
│   Feature integrada                 │
└──────────────────┬──────────────────┘
                   │
                   │ Crear release
                   ▼
┌─────────────────────────────────────┐
│          release/hito-1             │
│                                     │
│       Versión candidata             │
└──────────────────┬──────────────────┘
                   │
                   │ Lint
                   │ Build
                   │ E2E
                   │ PR #5
                   │ Review
                   │ Approval
                   ▼
┌─────────────────────────────────────┐
│               MAIN                  │
│                                     │
│   f787a1c                           │
│   release: entrega Hito 1 (#5)      │
└──────────────────┬──────────────────┘
                   │
                   │ QA final
                   │ Annotated Tag
                   ▼
┌─────────────────────────────────────┐
│              hito-1                 │
│                                     │
│   Entrega oficial Hito 1            │
│                                     │
│   Commit:                           │
│   f787a1c                           │
└─────────────────────────────────────┘
```

---

# 25. Flujo resumido

El proceso completo puede resumirse como:

```text
DESARROLLO
    │
    ▼
feature/hito1-contratos-api
    │
    │ commit
    │ 4232876
    ▼
PR #4
    │
    │ aprobación
    ▼
develop
    │
    │ 4a5093c
    ▼
release/hito-1
    │
    │ QA
    ▼
PR #5
    │
    │ aprobación
    ▼
main
    │
    │ f787a1c
    ▼
QA FINAL
    │
    ▼
tag hito-1
```

---

# 26. Convención de ramas

Durante el proyecto se utiliza una convención que identifica claramente el propósito de cada rama.

## Feature

```text
feature/<descripcion>
```

Ejemplo utilizado:

```text
feature/hito1-contratos-api
```

Estas ramas deben partir desde `develop`.

---

## Fix

```text
fix/<descripcion>
```

Utilizadas para correcciones específicas.

---

## Docs

```text
docs/<descripcion>
```

Utilizadas para documentación.

---

## Chore

```text
chore/<descripcion>
```

Utilizadas para tareas técnicas que no agregan directamente una funcionalidad.

---

## Release

```text
release/hito-X
```

Ejemplo:

```text
release/hito-1
```

Su propósito es preparar una versión candidata antes de integrarla a `main`.

---

# 27. Convención de Commits

Se utilizó una convención basada en **Conventional Commits**.

Tipos principales:

| Tipo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección |
| `docs:` | Documentación |
| `test:` | Pruebas |
| `refactor:` | Refactorización |
| `chore:` | Tareas técnicas |
| `release:` | Preparación o entrega de versión |

Ejemplos utilizados durante el Hito:

```text
feat: implementar contratos api del hito 1
```

y:

```text
release: entrega Hito 1
```

---

# 28. Protección de ramas

Las ramas principales no deben utilizarse para desarrollar directamente.

No se recomienda:

```text
Developer
    │
    ▼
commit directo
    │
    ▼
main
```

El flujo utilizado es:

```text
Developer
    │
    ▼
feature/*
    │
    ▼
Pull Request
    │
    ▼
Review
    │
    ▼
Approval
    │
    ▼
develop
    │
    ▼
release/*
    │
    ▼
Pull Request
    │
    ▼
Review
    │
    ▼
Approval
    │
    ▼
main
```

Durante el Hito 1, GitHub requirió aprobación de otro integrante antes de permitir la integración de los cambios protegidos.

Esto permitió mantener:

- Revisión de código.
- Trazabilidad.
- Integración controlada.
- Separación entre desarrollo y versión estable.
- Historial identificable.
- Versiones reproducibles.
- Protección de las ramas principales.

---

# 29. Regla para creación de Tags

Los tags de entrega deben crearse **después de integrar y validar la versión correspondiente en `main`**.

No deben crearse directamente sobre:

```text
feature/*
```

ni sobre:

```text
develop
```

ni sobre:

```text
release/*
```

antes del merge final.

El flujo correcto utilizado fue:

```text
feature
   ↓
develop
   ↓
release
   ↓
main
   ↓
QA
   ↓
tag
```

Esto asegura que el tag identifica exactamente una versión estable del proyecto.

---

# 30. Recuperar la versión entregada

Cualquier integrante o docente puede identificar la versión exacta correspondiente al Hito 1 utilizando el tag:

```text
hito-1
```

Para listar los tags:

```bash
git tag
```

Para revisar la información del tag:

```bash
git show hito-1
```

Para posicionarse exactamente sobre la versión entregada:

```bash
git checkout hito-1
```

Para verificar el commit objetivo:

```bash
git rev-list -n 1 hito-1
```

Resultado:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

---

# 31. Resultado final del Hito 1

Al finalizar el proceso:

```text
main
 │
 └── f787a1c
       │
       └── tag: hito-1
```

La versión oficial del Backend correspondiente al Hito 1 queda identificada mediante:

```text
hito-1
```

El tag apunta exactamente al commit:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

La versión fue validada mediante:

```text
npm run lint       PASS
npm run build      PASS
npm run test:e2e   PASS
```

Por lo tanto, el tag `hito-1` representa la versión estable, validada y entregable del Backend de StyleNow para este Hito.

---

# 32. Flujo recomendado para próximos Hitos

Para los siguientes Hitos se mantendrá el mismo criterio:

```text
develop
   │
   ├── feature/<funcionalidad-1>
   │          │
   │          └── PR ──────────────┐
   │                               │
   ├── feature/<funcionalidad-2>   │
   │          │                    │
   │          └── PR ──────────────┤
   │                               │
   ▼                               │
develop ◄───────────────────────────┘
   │
   │ Integración completa
   ▼
release/hito-X
   │
   │ QA / estabilización
   ▼
Pull Request
   │
   ▼
main
   │
   │ QA final
   ▼
tag hito-X
```

Ejemplo para el Hito 2:

```text
feature/productos-persistencia
            │
            ├─────────┐
            │         │
feature/usuarios-persistencia
            │         │
            ├─────────┤
            │         ▼
feature/autenticacion
            │      develop
            │         │
            └─────────┘
                      │
                      ▼
               release/hito-2
                      │
                      ▼
                    main
                      │
                      ▼
                   hito-2
```

---

# 33. Resumen de la entrega

| Concepto | Resultado |
|---|---|
| Proyecto | StyleNow Backend |
| Hito | Hito 1 |
| Framework | NestJS |
| Rama de integración | `develop` |
| Rama Feature principal | `feature/hito1-contratos-api` |
| PR de integración | `#4` |
| Rama de Release | `release/hito-1` |
| PR de Release | `#5` |
| Rama estable | `main` |
| Commit final | `f787a1cde3f4aa2faaa26809bffa740ddd4be105` |
| Tag oficial | `hito-1` |
| Tipo de Tag | Annotated Tag |
| Lint | PASS |
| Build | PASS |
| E2E | PASS |
| Estado | Entrega Hito 1 finalizada |

---

# 34. Conclusión

El Hito 1 del Backend de StyleNow fue desarrollado utilizando un flujo controlado de ramas, Pull Requests, revisiones y versiones.

La estrategia permitió separar claramente el desarrollo de funcionalidades de la versión estable del proyecto.

El flujo aplicado fue:

```text
Feature
   ↓
Pull Request
   ↓
Develop
   ↓
Release
   ↓
Pull Request
   ↓
Main
   ↓
Tag
```

La entrega final quedó identificada mediante el tag:

```text
hito-1
```

asociado al commit:

```text
f787a1cde3f4aa2faaa26809bffa740ddd4be105
```

De esta manera se mantiene una trazabilidad clara entre el código desarrollado, las revisiones realizadas, la integración del equipo y la versión oficialmente entregada para evaluación.