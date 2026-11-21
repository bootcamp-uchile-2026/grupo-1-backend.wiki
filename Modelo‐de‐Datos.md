# Modelo de Datos y Persistencia — StyleNow Hito 3

## Visión general

La API utiliza **TypeORM sobre MySQL 8.4**. El modelo físico vigente del Hito 3 se documenta mediante `docs/MER_FISICO_H3.md` y es la referencia preferente frente al MER conceptual de Hito 2.

## Dominios persistidos

| Dominio | Información |
|---|---|
| Catálogo | Productos, variantes, categorías, colecciones y publicaciones. |
| Identidad | Usuarios y credenciales derivadas con hash. |
| Compra | Carritos, líneas, pedidos, ítems y precios históricos. |
| Perfil | Direcciones y favoritos. |
| Experiencia | Looks y alertas. |
| Posventa | Cambios, devoluciones y eventos. |
| Logística | Envíos, estados y cancelaciones. |
| Imágenes | Metadatos SQL y asociaciones de galería; archivos en volumen. |

## Integridad

- Modelo documentado: **29 tablas y 44 claves foráneas**.
- El checkout debe preservar consistencia entre carrito, pedido y stock.
- Las credenciales no se exponen mediante DTO públicos.
- Un registro de solicitud de devolución referencia ítems reales del pedido.
- Una imagen necesita tanto registro SQL como archivo físico publicable.

## Migraciones

Las migraciones se ejecutan explícitamente en bases autorizadas. `synchronize` y `migrationsRun` permanecen desactivados. No usar `migration:run` contra una instancia remota o compartida por simple conveniencia.

## Transacciones y rollback

Las transacciones TypeORM previenen inserciones parciales del checkout; las operaciones anidadas usan la transacción vigente. Rollback SQL no revierte operaciones externas de archivos ni garantiza atomicidad DDL.

## Limitación de normalización

Las evidencias de integridad referencial **no implican conformidad total con 1FN/3FN**. La entrega declara pendientes sobre JSON de checkout, datos derivados o duplicados y unicidad natural de variantes.

## Referencias

- [MER físico Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/MER_FISICO_H3.md)
- [Entrega Hito 3](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/docs/ENTREGA_H3.md)
- [README](https://github.com/bootcamp-uchile-2026/grupo-1-backend/blob/develop/README.md)
