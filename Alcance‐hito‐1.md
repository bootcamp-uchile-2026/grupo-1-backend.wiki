# Alcance Hito 1 — Antecedente histórico

**Documento histórico.** El contenido de esta página corresponde al primer hito y no describe por sí solo la arquitectura vigente 0.3.0.

## 1. Objetivo original

Establecer las bases del Backend StyleNow mediante NestJS/TypeScript: estructura ejecutable, controladores, servicios, DTO de entrada/salida y contratos REST documentados en Swagger.

## 2. Funcionalidades previstas

- Home, Header y catálogo.
- Productos y filtros.
- Categorías y colecciones.
- Registro, login y logout.
- Carrito y favoritos.
- Comunidad editorial.

Las pantallas se resolvían reutilizando recursos de dominio. No se creaba un controller por pantalla.

## 3. Alcance técnico de aquella etapa

- Organización de módulos y carpetas.
- Contratos HTTP y DTO iniciales.
- Datos simulados en memoria.
- Documentación Swagger.
- Flujo Git y versionamiento del hito.

No se exigía todavía persistencia SQL, JWT real ni transacciones de checkout.

## 4. Qué cambió en Hito 3

| Concepto | Hito 1 | Hito 3 — 0.3.0 |
|---|---|---|
| Persistencia | Simulada / memoria | TypeORM + MySQL 8.4 obligatorios |
| Registro | Contrato inicial | Hash scrypt y transacción SQL |
| Login | Estructura preliminar | JWT Bearer |
| Catálogo | DTO y filtros | Consulta SQL paginada |
| Carrito | Contrato HTTP | Persistencia y stock validado |
| Pedido | Previsto | Checkout transaccional |
| Posventa | Conceptual | Registro, consultas e historial |
| Comunidad | Contenido de lectura | Sigue como recurso público de lectura |

## 5. Referencia histórica

- Tag original: `hito-1`.
- Commit histórico informado en la especificación inicial: `f787a1cde3f4aa2faaa26809bffa740ddd4be105`.

## 6. Uso de esta página

Esta página ayuda a explicar la **evolución académica del proyecto**. Para contratos vigentes consultar [API y Endpoints](API-y-Endpoints), [Arquitectura Backend](Arquitectura-Backend) y [Swagger](Swagger).
