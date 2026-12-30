# Forge · diseño móvil

## Dirección

Carbón, lima y tipografía del sistema. La interfaz debe dejar claro qué entrenar, qué serie está realizada y qué información quedó guardada. No se muestran cifras de progreso de ejemplo como si fueran reales.

- Fondo: #101411.
- Superficie: #1b231d.
- Borde: #334237.
- Texto: #f4f5ed.
- Texto secundario: #b0bdb0.
- Acción: #c9f36a.
- Validación: #ffb4aa.

## Adaptación y respuesta

- Contenido centrado de hasta 760 puntos; márgenes menores por debajo de 360.
- Filas que se reacomodan y botones cuyo texto puede envolver sin quedar cortado.
- Acciones principales de al menos 50 puntos y controles secundarios de al menos 44.
- Campos de 16 puntos, notas multilínea, apoyo al escalado del texto y al teclado.
- Iconos Ionicons del mismo sistema, sin glifos decorativos duplicados en la navegación.
- Los temporizadores actualizan su propio componente y usan fechas absolutas; no vuelven a crear toda la pantalla ni se guardan en la base cada cuarto de segundo.
- La biblioteca utiliza FlatList y filtros memorizados. La persistencia se hace al confirmar acciones.
- El historial conserva texto completo de las notas; las tarjetas de resumen pueden mostrar un extracto.

## Skill aplicada

Se usó la skill ImageGen en modo integrado para crear una imagen decorativa propia de cabecera. La interfaz está construida con componentes React Native; no es una captura generada ni una segunda app web.

Recurso integrado: C:\Users\carlo\OneDrive\Escritorio\App Gym\mobile\assets\forge-header.png

Prompt final usado:

> Use case: photorealistic-natural. Asset type: wide editorial header background for the existing Forge Gym native mobile fitness app. Create a premium, quiet gym still life: one pair of dark iron dumbbells and a few weight plates on a matte charcoal gym floor, subtle realistic chalk dust and a restrained lime reflected edge light. Wide panoramic composition, equipment grouped on the right half, left half very dark and uncluttered so native white text can be overlaid later. Close, tactile material detail, realistic proportions, low-key soft side lighting, focused calm athletic mood. Existing app palette: near-black charcoal #101411 and lime #c9f36a, no purple. No people, no lettering, no typography, no logos, no watermark, no UI screenshot, no borders. Produce a wide landscape image suitable for cropping to a short mobile card. The actual interface will be coded separately.

La imagen fue inspeccionada y copiada al proyecto. No se usó el modo CLI ni una clave de API del usuario. No se incluyen medios de ejercicios de Gym visual; sus permisos son independientes del catálogo de datos.

## Validación pendiente en teléfonos

Comprobar texto grande, teclado de números/decimales, hojas de edición, contraste en brillo bajo y alcance de los controles con una mano. Una exportación de código y una vista previa no certifican estos comportamientos físicos.
