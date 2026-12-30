# Forge · ruta del proyecto

## Implementado en la app móvil 0.2

- [x] Expo, React Native, TypeScript y SQLite; una sola app Android/iOS.
- [x] Catálogo local, búsqueda y filtros, sin dificultad inventada ni límite de 60 resultados.
- [x] Rutinas reutilizables, nombres, días y orden de ejercicios.
- [x] Series, repeticiones, peso y descanso previstos; registro real por serie.
- [x] Añadir o quitar series durante la sesión sin alterar su plantilla.
- [x] Notas generales de rutina y de cada ejercicio del plan.
- [x] Notas de sesión y de cada ejercicio realizado, guardadas en el historial.
- [x] Consulta del último entrenamiento del ejercicio, pesos y anotaciones anteriores.
- [x] Cronómetro con pausa, continuación y vueltas; duración y vueltas en el historial.
- [x] Descanso por fecha final, estable al volver a la app.
- [x] Metas de peso corporal, carga y repeticiones; mediciones e historial de progreso.
- [x] Metas vinculadas a ejercicios, actualizadas desde series realizadas.
- [x] Recordatorios diarios, en días de entrenamiento o solo hoy.
- [x] Hábitos completados por fecha; el estado de ayer no marca el día de hoy.
- [x] Programación local de avisos, únicamente tras la elección del usuario y permiso del sistema.
- [x] Aviso opcional de descanso; retirada de programaciones al desactivar o editar recordatorios.
- [x] Frase aleatoria al entrar a Inicio y estadísticas calculadas desde sesiones, inicialmente en cero.
- [x] Respaldo JSON con notas, metas, hábitos, tiempos y sesiones.
- [x] Compatibilidad de respaldos nativos v1 y conversión de archivos JSON del estado antiguo.
- [x] Migración SQLite v1 → v2 sin borrar rutinas ni sesiones.
- [x] Prototipo Vite retirado de App Gym. Respaldo y archivo reversible fuera del proyecto.
- [x] Imagen de cabecera propia con ImageGen; iconos coherentes y diseño adaptable.
- [x] Relojes aislados para evitar redibujar todo el formulario varias veces por segundo.
- [x] Dashboard con meta semanal persistente, calendario navegable y resumen de carga, series y tiempo.
- [x] Visuales libres de Flow para 1.257 ejercicios, con miniaturas, reproducción, pausa y posiciones manuales.
- [x] Compartir rutinas por enlace, QR y archivo; recibir con validación, vista previa y guardado sin duplicados.
- [x] Racha actual y mejor racha, frase compacta al principio y resúmenes de metas/hábitos visibles en Inicio.
- [x] Frases inspiradas en anime, selección aleatoria sin repetición inmediata y cronómetro en la esquina superior.
- [x] Meta semanal opcional con acción para quitarla; botón Ver mis metas claramente visible en Progreso.
- [x] Check de ejercicio completo y parcial durante la sesión; no altera plantillas ni historial.
- [x] Checks interactivos en la rutina y en la sesión; ejercicios nuevos incorporados al entrenamiento en curso sin reemplazar registros.
- [x] Formularios con cierre fijo, áreas seguras, notas separadas y adaptación al teclado; controles limitados al ancho disponible.
- [x] Textos y acciones unificados; filtros y búsqueda de músculos/equipos en español.
- [x] Estados vacíos con acciones claras y respaldos con vista previa antes de importar.
- [x] TypeScript y ESLint sin errores; 54 pruebas automáticas pasan.
- [x] Perfil APK independiente, identificador Android y proyecto EAS vinculados; Expo Doctor pasa sus 20 controles tras instalar expo-font y alinear parches de SDK 58.
- [x] APK Android 0.2.0, compilación 2, generado y firmado con EAS; archivo en apk y guía en APK-PRUEBAS.md. Instalación física pendiente.

«Implementado» no significa «probado en todos los teléfonos». Las notificaciones y el comportamiento de segundo plano necesitan verificarse en dispositivos reales.

## Por revisar contigo en tu iPhone y con tus amigos en Android

- [ ] Abrir con Expo Go compatible con SDK 58.
- [ ] Crear rutina, anotar indicaciones, elegir días y añadir/reordenar ejercicios.
- [ ] Cerrar y abrir la app: la rutina y sus notas deben conservarse.
- [ ] Empezar sesión, registrar pesos distintos por serie y añadir otra serie.
- [ ] Guardar notas del día y del ejercicio; salir y retomar.
- [ ] Pausar/continuar cronómetro, registrar vueltas y comprobar el descanso al volver del bloqueo.
- [ ] Terminar y consultar fechas, pesos, notas, tiempos y vueltas en Progreso.
- [ ] Comprobar que la plantilla original sigue disponible y no cambió sus series previstas.
- [ ] Abrir el ejercicio y revisar lo registrado la última vez.
- [ ] Crear metas manuales y vinculadas, y comprobar sus mediciones.
- [ ] Crear un hábito, marcarlo, cambiar de día y consultar sus fechas registradas.
- [ ] Habilitar avisos de forma explícita; probarlos con la app abierta y en segundo plano.
- [ ] Editar/desactivar/eliminar un recordatorio y verificar sus avisos pendientes.
- [ ] Exportar/importar JSON sin duplicados; comprobar el selector de archivos de cada sistema.
- [ ] Compartir una rutina por QR/enlace/archivo entre iPhone y Android; en Expo Go, recibir desde dentro de Forge.
- [ ] Probar entrada directa por `forgegym://import` en una compilación de Forge instalada.
- [ ] Completar/desmarcar un ejercicio, salir y volver, añadir una serie y confirmar que la próxima sesión empieza sin marcas.
- [ ] Revisar teclado, letra grande, botones, pantallas pequeñas y botón Atrás de Android.
- [ ] Probar sin conexión una distribución instalada. En desarrollo, el código y recursos deben llegar al teléfono antes de desconectar el servidor.

## Próximas etapas

1. Corregir lo que encontremos en las pruebas físicas.
2. Revisar la ejecución representada por los visuales libres y cubrir los 67 ejercicios sin ilustración. Los medios de Gym visual no se distribuyen.
3. Afinar accesibilidad y rendimiento con datos reales de uso.
4. Completar las pruebas del APK Android con amigos y preparar iOS con TestFlight y la cuenta de Apple Developer correspondiente.
5. Añadir cuenta opcional, respaldo remoto y sincronización; evaluar PostgreSQL para el servidor cuando se necesite.

La interfaz principal está en español. Los nombres originales de ejercicios se conservan. La traducción completa de la interfaz a inglés/portugués se revisará en una etapa separada; no hay otra copia web de la aplicación.

## Control

- Pendiente → En curso → Por revisar → Terminado.
- Cada cambio importante debe tener una comprobación concreta.
- Las rutinas son plantillas; las sesiones guardan su propia copia de ejercicios, series y notas.
- Git está en `mobile`; las modificaciones actuales se pueden revisar allí y aún no se han publicado en GitHub.
- Los datos que solo estén en el navegador anterior no se extraen automáticamente. Se puede importar su archivo JSON exportado.

## Dependencias antes de distribuir

La instalación usó versiones compatibles con Expo SDK 58. Al preparar el APK, la instalación informó 26 alertas en el árbol completo (25 moderadas y 1 alta). El análisis con npm audit --omit=dev informó 12 moderadas y ninguna alta o crítica, en la cadena de herramientas del SDK. Revisar las correcciones compatibles antes de publicar en tiendas; no aplicar una actualización forzada que cambie de SDK sin comprobarla. No se ha publicado un servidor ni una app en las tiendas.
