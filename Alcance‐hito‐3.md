# Alcance Hito 3 — StyleNow 0.3.0

## Objetivo

Integrar persistencia SQL real, seguridad, reglas transaccionales, pruebas y documentación reproducible sobre la API NestJS de StyleNow.

## Implementado en el código integrado

- TypeORM + MySQL 8.4 como única persistencia operativa.
- Contratos de repositorio con bindings SQL; sin fallback dummy.
- Migraciones manuales, no automáticas en arranque.
- Registro con hash scrypt, login JWT Bearer y guards.
- Propiedad de recursos y permisos adicionales para acciones administrativas.
- Catálogo, productos, variantes, categorías y colecciones.
- Carrito, favoritos, perfiles y direcciones.
- Checkout transaccional con decremento de stock y vaciado del carrito.
- Looks, alertas y comunidad editorial de lectura.
- Solicitudes de posventa, historial y operaciones logísticas.
- Carga y publicación de imágenes con almacenamiento persistente.
- DTO, Swagger/OpenAPI, validaciones y errores estructurados.

## QA certificada en la entrega técnica

El documento `docs/ENTREGA_H3.md` informa **156 pruebas unitarias y 165 E2E (321 PASS)**, más seis laboratorios MySQL y uno integrado, y 19 verificaciones de arranque. El resultado corresponde al cierre local documentado, no equivale a una verificación automática de cada despliegue remoto.

El MER físico vigente documenta **29 tablas y 44 FK**.

## Pendientes declarados

- Normalización de BD pendiente en varios aspectos; no se afirma tercera forma normal completa.
- Cookie HttpOnly solicitada como requisito académico no implementada: se conserva JWT Bearer.
- No hay refresh token, revocación en logout o recuperación de contraseña.
- No hay pagos/reembolsos reales, notificaciones automáticas, ni funciones sociales de likes/comentarios.
- Tres hallazgos moderados de dependencias reportados en el cierre, sin actualización mayor aplicada.
- Entrega académica, video, PDF, publicación Docker Hub, tag remoto y despliegue AWS requieren evidencia independiente.
- Integración React–NestJS–MySQL extremo a extremo debe verificarse en el entorno compartido.

## Evidencia

- [ENTREGA_H3.md](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)
- [ENDPOINTS_H3.md](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENDPOINTS_H3.md)
- [MER_FISICO_H3.md](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)
