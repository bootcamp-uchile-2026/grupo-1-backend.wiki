# Swagger / OpenAPI — StyleNow 0.3.0

## 1. Propósito

La API documenta sus recursos mediante **Swagger/OpenAPI**, para que Backend, Frontend y QA compartan rutas, parámetros, esquemas y respuestas HTTP verificables.

## 2. Acceso local

Con `PORT=3000` y `SWAGGER_PATH=api`:

- Interfaz: `http://localhost:3000/api`
- JSON de especificación: `http://localhost:3000/api-json`

**Importante:** las rutas de negocio son `/productos`, `/auth/login`, etc., **no** `/api/productos`.

## 3. Ejecución

1. Instalar dependencias: `npm ci`.
2. Configurar un MySQL autorizado y todas las variables de entorno obligatorias.
3. Configurar `JWT_SECRET` válido, con 32 bytes como mínimo.
4. Iniciar: `npm run start:dev`.
5. Abrir Swagger en el puerto configurado.

La aplicación falla antes de escuchar si la configuración SQL o el secreto JWT es inválido. No hay fallback a datos dummy.

## 4. Qué documenta Swagger

- Operaciones y agrupación por recursos.
- Parámetros de ruta y query.
- DTO y ejemplos de request body.
- Esquema JWT Bearer para rutas protegidas.
- Códigos HTTP de éxito y error.
- Esquemas de respuestas paginadas y recursos anidados.

## 5. Cómo probar un endpoint público

Usar **GET /productos** → **Try it out** → **Execute**. Puede probarse `categoria=mujer`, `pagina=1`, `limite=12`. El resultado debe tener `productos`, `pagina`, `limite`, `total`.

## 6. Cómo probar un endpoint privado

1. Ejecutar `POST /auth/login` con una cuenta de demostración autorizada.
2. Copiar temporalmente el `accessToken` a la función de autorización Bearer de Swagger.
3. Consultar `GET /usuarios/:usuarioId/carrito` usando el ID de esa cuenta.
4. Cerrar la sesión del navegador de demostración y eliminar tokens de notas o capturas.

**Nunca publicar contraseñas ni tokens en la Wiki, Git o un video.** Utilizar HTTPS o túnel seguro, no HTTP público con credenciales.

## 7. Verificación de versión

El proyecto identifica `0.3.0` en el paquete y configuración predeterminada; `APP_VERSION` puede modificarse por entorno. **La versión mostrada por Swagger debe contrastarse con el artefacto realmente desplegado**. Que dos APIs expongan rutas similares no prueba equivalencia de implementación.

## 8. Fallas comunes

| Síntoma | Interpretación |
|---|---|
| 400 | Parámetro o DTO inválido. |
| 401 | JWT ausente, inválido o expirado. |
| 403 | Permiso insuficiente para operación administrativa. |
| 404 | Recurso no encontrado o inaccesible según propiedad. |
| 409 | Conflicto de negocio o idempotencia. |
| Error al iniciar | Revisar MySQL, migraciones autorizadas y JWT. |

## Referencias

- [README](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
- [Inventario de endpoints H3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENDPOINTS_H3.md)
