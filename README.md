# Forge Gym · una sola aplicación móvil

Abre `C:\Users\carlo\OneDrive\Escritorio\App Gym` en VS Code.

Desde una terminal en esa carpeta:

```powershell
npm start
```

El comando arranca el único cliente, que está en `mobile`. No hay otro frontend ni servidor Vite en el proyecto. Los archivos del prototipo se retiraron a un archivo externo y también existe un respaldo ZIP fuera de esta carpeta.

## Probar en tu iPhone

1. Instala Expo Go compatible con Expo SDK 58.
2. Conecta la computadora y el teléfono a la misma red Wi-Fi.
3. Ejecuta `npm start` y abre el QR con la cámara del iPhone.
4. En Android, tus amigos pueden usar Expo Go y el mismo QR mientras tengan acceso a esa red.

En Windows no necesitas SQLite de escritorio ni PostgreSQL para esta etapa. SQLite vive dentro de la aplicación. El simulador de iOS requiere macOS; aquí usamos tu iPhone físico. Las versiones instalables de Android se generan con EAS mediante el perfil preview. Consultá APK-PRUEBAS.md para instalar, compartir y probar el APK.

Si faltan dependencias o cambias de computadora, ejecuta `npm run setup` antes de `npm start`.

## Qué incluye

- Biblioteca local de 1.324 ejercicios, búsqueda y filtros. Instrucciones en español y nombres originales en inglés.
- Rutinas reutilizables con días de entrenamiento, series, repeticiones, peso, descanso y notas generales y por ejercicio.
- Compartir una rutina por enlace, QR o archivo, con notas opcionales y vista previa antes de guardar. No requiere registro. Consultá `COMPARTIR-RUTINAS.md` para probar entre teléfonos y conocer el uso con Expo Go.
- Sesión con registro individual de series, posibilidad de añadir o quitar series, notas y recuperación de la sesión en curso.
- Check de ejercicio completo, estados pendiente/parcial/completado y progreso de ejercicios y series. Las marcas pertenecen al entrenamiento en curso, no a la plantilla.
- Los checks también están en la vista de la rutina. Marcar un ejercicio antes de empezar inicia la sesión con confirmación. Si agregás un ejercicio a esa rutina durante el entrenamiento, se incorpora pendiente a la sesión sin cambiar los pesos ni las notas de los ejercicios anteriores.
- Desde la rutina se pueden revisar los visuales, editar, abrir notas, reordenar y finalizar el entrenamiento; las acciones están distribuidas en filas separadas.
- Cronómetro con pausa, continuación y vueltas, además del descanso entre series.
- Historial con fechas, pesos, repeticiones, duración y notas. Cambiar la rutina no cambia una sesión guardada.
- Consulta de la última vez que hiciste un ejercicio, con sus notas.
- Metas de peso, carga y repeticiones, mediciones manuales y seguimiento desde ejercicios vinculados.
- Hábitos y recordatorios diarios, por días de entrenamiento o solo hoy. La marca de completado se guarda por fecha.
- Notificaciones locales opcionales para recordatorios y descansos. El permiso se pide únicamente al elegir Activar avisos en Hábitos.
- Frase aleatoria al entrar a Inicio, estadísticas reales, respaldo y restauración de rutinas, sesiones, notas, metas, hábitos y cronómetro.
- Dashboard con meta semanal opcional: se puede crear, editar y quitar con la X junto a Editar meta. Quitarla conserva los entrenamientos guardados.
- Inicio con frase compacta antes del entrenamiento y cronómetro en la esquina superior derecha. Las frases cambian al volver a Inicio o regresar a la app desde segundo plano mientras Inicio está abierto, sin repetir la anterior. Incluye ocho frases originales inspiradas en anime, identificadas como tales.
- Racha actual y mejor racha de días consecutivos, calendario de rutinas y accesos a metas y hábitos. En Progreso, Ver mis metas es un botón con borde. Metas permite crear, editar, registrar avances y consultar mediciones; Hábitos permite marcar, editar y activar sus recordatorios.
- Ilustraciones libres para 1.257 ejercicios, miniaturas y reproducción por cuadros con pausa y avance manual. Los otros 67 conservan las instrucciones, sin sustituirlos por otra ilustración.

Los visuales se cargan de una revisión fija de Flow Exercise Dataset y se guardan en caché. Necesitan conexión la primera vez; el sistema puede liberar la caché. Son ilustraciones SVG animadas, no los GIF de Gym visual del prototipo. El catálogo, las instrucciones y tus registros siguen disponibles sin conexión. Consulta `VISUALES.md` para conocer la fuente y cobertura.

## Primer recorrido

1. Crea una rutina y escribe sus notas; selecciona los días si deseas recordatorios de entrenamiento.
2. Agrega dos ejercicios; configura series, repeticiones, peso y sus anotaciones.
3. Empieza la sesión. Prueba pausa y vuelta del cronómetro.
4. Ajusta y marca una serie, añade otra, guarda una nota del ejercicio y una nota general.
5. Sal y vuelve a entrar; revisa que los datos guardados y el tiempo sigan ahí.
6. Termina la sesión. En Progreso abre su detalle y revisa pesos y notas.
7. Vuelve a la rutina y al ejercicio; la plantilla debe seguir disponible y podrás consultar lo anterior.
8. Crea una meta y un recordatorio; prueba la marca de hábito en diferentes días.
9. Si quieres avisos, actívalos explícitamente y prueba uno cercano con el teléfono bloqueado.
10. Exporta un respaldo desde Inicio → Mis datos y respaldo; importarlo otra vez no debe duplicar registros.
11. Desde una rutina, compartí su QR o enlace y recibilo en el otro teléfono. En Expo Go, usá Rutinas → Recibir rutina. Revisá el plan antes de guardarlo.

Los cambios del plan se guardan con sus botones. Los campos de una serie y las notas se guardan al confirmar, marcar la serie o el ejercicio, terminar o usar Guardar y salir. Si cierras a la fuerza antes de confirmar un campo, ese cambio sin guardar puede perderse.

Los formularios de ejercicios, metas y hábitos tienen cierre fijo en el encabezado, desplazamiento para llegar a todas las opciones y espacio para el teclado de iOS. Los campos de notas no comparten la fila de series/peso. Cambiar un plan existente no reemplaza lo registrado en una sesión; los ejercicios nuevos se añaden como copias independientes.

## Verificaciones

```powershell
npm run typecheck
npm run lint
npm test
```

Las pruebas usan Node.js 24 y SQLite del propio Node para comprobar las reglas y consultas utilizadas por la app. No sustituyen las pruebas en iPhone y Android. La ruta y la lista de comprobaciones reales están en `RUTA-DEL-PROYECTO.md`.

## Respaldo e importación anterior

La base nativa es `forge-gym.db`. Al actualizar el esquema se conservan las rutinas y sesiones existentes. La importación agrega identificadores nuevos sin reemplazar cambios locales ni activar permisos de notificaciones en otro teléfono.

También se aceptan archivos JSON exportados del estado `forge-gym-state` del antiguo prototipo. La importación conserva su plan, nombres, metas, recordatorios y sesiones fechadas. Como aquel prototipo no registraba cada serie realizada, sus sesiones importadas identifican ese límite en las notas; no inventan series completadas. Los datos que solo estén en un navegador anterior no se transfieren automáticamente.

## Organización

- `mobile/src/app`: navegación Expo Router.
- `mobile/src/screens`: pantallas.
- `mobile/src/domain`: reglas de entrenamiento, progreso, hábitos y cronómetro.
- `mobile/src/storage`: SQLite, migraciones y respaldos.
- `mobile/src/notifications`: avisos locales y reconciliación de programaciones.
- `mobile/src/data`: catálogo y frases.
- `mobile/assets`: recursos de diseño.
- `mobile/tests`: pruebas de reglas, compatibilidad y SQLite.

La raíz contiene los accesos de terminal y documentación; `mobile` contiene toda la aplicación. No es necesario mantener una copia web del proyecto anterior.

## Antes de publicar

Falta validar en dispositivos reales teclado, texto grande, segundo plano, importación de archivos y entrega de avisos. Los ajustes de notificaciones y ahorro de energía del teléfono pueden afectar la entrega. No hay cuenta, servidor ni sincronización automática. También hay alertas transitivas en herramientas del SDK, documentadas en la ruta del proyecto para revisar antes de distribución.

El catálogo de datos es MIT; las licencias están en `mobile/third-party`. No se incluyen medios de Gym visual. La cabecera visual fue creada para Forge con ImageGen.
