# Arquitectura Backend — StyleNow 0.3.0

**Proyecto:** Grupo 1 — Bootcamp Backend Universidad de Chile  
**Estado:** arquitectura integrada en `develop` · Hito 3

## 1. Propósito

StyleNow utiliza una API REST en **NestJS 11 y TypeScript**, con datos persistidos mediante **TypeORM y MySQL 8.4**. Los clientes consumen contratos JSON documentados con Swagger/OpenAPI. La versión 0.3.0 **requiere MySQL** y no dispone de un fallback operativo a repositorios dummy.

## 2. Arquitectura en capas

```text
Frontend React / clientes HTTP
           |
           v
      Controllers  <-- Guards, Pipes, DTO
           |
           v
        Services   <-- reglas de negocio
           |
           v
 Puertos de repositorio
           |
           v
 Adaptadores TypeORM
           |
           v
        MySQL 8.4
```

| Capa | Responsabilidad |
|---|---|
| Controller | Publicar rutas HTTP y delegar operaciones. |
| DTO / Pipes | Validar parámetros, cuerpo, query y tipos. |
| Guards | Autenticar JWT y aplicar protección. |
| Service | Coordinar reglas, propiedad y operaciones. |
| Repositorio (puerto) | Contrato de acceso a información. |
| Adaptador TypeORM | Ejecutar lectura y escritura SQL. |
| MySQL | Fuente de datos persistente. |

## 3. Módulos NestJS

La composición principal está en `src/app.module.ts` e incluye módulos de **persistencia, seguridad, imágenes, logística, usuarios, productos, categorías, colecciones, comunidad, carrito, autenticación, direcciones, favoritos, looks, alertas, pedidos y cambios/devoluciones**.

Los módulos se agrupan por dominio, no por pantalla. Por ello, Home, Header y Ficha de Producto reutilizan servicios existentes y no necesitan controladores dedicados.

## 4. Persistencia y esquema

- MySQL 8.4 mediante TypeORM; el arranque falla si faltan SQL o configuración JWT válida.
- `synchronize` y `migrationsRun` desactivados; las migraciones se ejecutan expresamente sobre bases autorizadas.
- El MER físico de Hito 3 documenta **29 tablas y 44 claves foráneas**.
- La existencia de FK no equivale a una certificación de normalización completa en tercera forma normal; hay pendientes declarados.
- La persistencia cubre identidad, catálogo, pedidos, carrito, favoritos, looks, alertas, posventa y logística.

### Transacciones

El checkout verifica stock, registra pedido e ítems, descuenta inventario y vacía el carrito en una transacción. Se utiliza rollback ante fallos. Las operaciones anidadas participan en la transacción existente; no se garantiza rollback de archivos externos ni DDL.

## 5. Seguridad

- `POST /auth/registro` guarda contraseñas con **scrypt y sal aleatoria**.
- `POST /auth/login` emite JWT Bearer; rutas privadas requieren `Authorization: Bearer {accessToken}`.
- Los recursos del usuario se protegen mediante comprobaciones de propiedad.
- La gestión de imágenes requiere además `productos.imagenes.gestionar` y las operaciones de logística requieren autorización operativa.
- `POST /auth/logout` no revoca inmediatamente JWT. No hay refresh token ni recuperación de contraseña en esta versión.

## 6. Imágenes

Las imágenes publicadas se sirven desde `GET /imagenes/productos/:archivo`. Los archivos residen en un directorio persistente y MySQL conserva asociaciones y metadatos. Portada (`imagenUrl`) y galería (`imagenes[]`) son campos independientes. No se deben almacenar archivos en volúmenes efímeros.

## 7. Observabilidad, validación y arranque

Los errores HTTP incluyen `statusCode`, `message`, `error`, `requestId`, `timestamp` y `path`. Los logs evitan exponer cuerpos, credenciales y cabeceras sensibles.

Variables imprescindibles: `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`, `JWT_SECRET`. Configuración adicional: `PORT`, `CORS_ORIGENES`, `APP_VERSION`, `IMAGENES_DIRECTORIO`.

## 8. Límites conocidos

No se implementan pagos reales, reembolsos automáticos, refresh token, revocación de JWT, notificaciones de alertas ni una red social con comentarios y likes. La normalización completa y algunos catálogos comerciales permanecen pendientes.

## Referencias

- [AppModule](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/app.module.ts)
- [README técnico](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
- [MER físico Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)
- [Entrega Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)
