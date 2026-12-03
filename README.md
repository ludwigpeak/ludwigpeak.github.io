g# interpretandoando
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
NOVEDADES 0.2.1 R0
Versión, ícono y empaquetado
Se actualizó la numeración de la versión para preparar el lanzamiento en la tienda de aplicaciones sin conflictos con entregas anteriores.

Se generó el ícono de la aplicación en distintos tamaños y capas a partir de la imagen base para que se vea correctamente en la pantalla y el menú de la tableta.

Se completó la compilación de publicación y se verificó la instalación y el funcionamiento en la tableta.

Apariencia, comodidad visual y fluidez
Se renovó el estilo visual con un degradado suave desde el centro hacia los bordes y tarjetas translúcidas con efecto de vidrio y borde sutil.

Se quitó la barra de título superior de la pantalla principal y se mejoró la barra inferior para que el indicador se desplace con suavidad y resalte la sección activa con un contorno naranja.

Se redujo el efecto de desenfoque y sombra en las tarjetas y se limitaron las actualizaciones de pantalla cuando el cronómetro no está en marcha, haciendo que la aplicación se sienta más ágil y sin tirones.

Se eliminó un destello rojo breve que aparecía al guardar registros.

Se corrigieron símbolos dañados y se recuperaron las tildes y letras en español en toda la aplicación.

Se cuidó que los textos y botones se acomoden bien en pantallas pequeñas, horizontales o con letras más grandes.

Perfil, horarios, monedas y avisos
Se corrigió el guardado de los datos del perfil (frecuencia de pago, días laborales, metas mensuales, días de cobro y horarios habituales) conservando compatibilidad con configuraciones previas.

Se mejoró el manejo de zonas horarias, el formato de horas y fechas, y el control del reloj para detectar cambios bruscos en la hora del dispositivo.

Se perfeccionó el cálculo y la consulta de tipos de cambio desde dólares hacia la moneda elegida, conservando el último valor disponible sin conexión, avisando ante cambios bruscos y guardando el dato de referencia al exportar reportes.

Se incorporó un cronómetro visible en la barra de notificaciones mientras se registra tiempo y se ajustó la opción para quitar anuncios o restaurar la compra.
