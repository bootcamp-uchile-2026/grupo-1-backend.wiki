# Seguridad y Autenticación — StyleNow 0.3.0

## Objetivo

Proteger identidad, recursos privados y acciones administrativas, manteniendo respuestas públicas con información estrictamente necesaria.

## Autenticación

- `POST /auth/registro`: usuario + credencial + carrito en transacción SQL.
- Contraseñas almacenadas como hash **scrypt con sal aleatoria**, nunca en texto plano.
- `POST /auth/login`: devuelve `usuario`, `accessToken`, `tipoToken=Bearer` y `expiraEnSegundos`.
- Rutas privadas: `Authorization: Bearer {accessToken}`.
- `POST /auth/logout`: respuesta de confirmación, **sin revocación del JWT**.

## Autorización

- Guards verifican JWT y acceso al recurso.
- La ruta con `usuarioId` no autoriza por sí sola a consultar datos de otra persona.
- La carga de imágenes exige permiso SQL `productos.imagenes.gestionar`.
- Los operadores logísticos se autorizan adicionalmente mediante configuración del entorno.
- JWT válido no concede automáticamente capacidades administrativas.

## Validación

DTO, pipes y reglas de negocio verifican tipos, rangos, existencia, stock, variantes e identidad. Los errores incluyen un `requestId` para correlación. Los logs omiten cuerpos y cabeceras sensibles.

## Seguridad operativa

- Nunca versionar `.env`, secretos, tokens, contraseñas ni credenciales demo.
- Utilizar HTTPS en accesos remotos, especialmente login y operaciones administrativas.
- Los archivos cargados validan tipo real y límites antes de publicarse.
- Configurar `CORS_ORIGENES` con los orígenes autorizados; CORS no reemplaza los guards.
- Ejecutar SQL y migraciones solamente en bases aprobadas.

## Limitaciones expresas

- No hay cookie HttpOnly para autenticación: se conserva Bearer JWT.
- No hay refresh token ni revocación inmediata al cerrar sesión.
- No hay recuperación de contraseña ni rate limiting de login/registro.
- No existe sistema uniforme de roles; ciertos permisos se controlan específicamente.
- La entrega reportó tres alertas moderadas de dependencias sin corrección mayor automática.

## Referencias

- [AuthController](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/src/controllers/auth.controller.ts)
- [README](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
- [ENTREGA H3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)
