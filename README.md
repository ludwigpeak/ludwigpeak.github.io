# interpretandoando
repositorio de la app interpretando, ando.
# Interpretando, ando.

Aplicación local de registro de tiempo e ingresos estimados para intérpretes, construida en Flutter con integración nativa para Android y iOS.

## Características principales

- **Cronómetro de jornada y llamada:** Seguimiento en vivo (`draft` con estado `active`), pausas/descansos y captura manual o en revisión antes de guardar.
- **Reloj en barra de notificaciones (Android):** Canal nativo (`mx.interpretes/storage` -> `setTimerBar`) que activa una notificación persistente con cronómetro nativo mientras el timer está activo y la retira al pausar, finalizar o cerrar.
- **Divisas y FX:** Moneda base en **USD** con conversión dinámica hacia monedas seleccionadas por el usuario (`MXN`, `COP`, `UYU`, `GTQ`, `CLP`, `PEN`, `ARS`, `BRL`, `CRC`, `DOP`, `BOB`, `PYG`, `HNL`, `NIO`), soporte de cotización manual o consulta externa y exportación CSV con snapshot.
- **Compras dentro de la app (`in_app_purchase`):** Producto no consumible `remove_ads` (`Quitar anuncios` y `Restaurar compra`) para deshabilitar banner e intersticiales (`adsRemoved`).
- **Almacenamiento y respaldos:** Base local privada (`PrivateDatabase`) y respaldo/restauración portátil (`PortableBackup`, `seal` / `open` / `export` / `import` / `checkpoint` / `erase`).
Politica de privacidad : https://ludwigpeak.github.io/PoliticaDePrivacidad.md
