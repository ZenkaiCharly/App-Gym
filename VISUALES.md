# Dashboard y visuales de ejercicios

## Inicio

Se recuperaron la meta semanal, racha, sesiones completadas y ejercicios del día del prototipo. Se añadieron un calendario de lunes a domingo, acceso a las rutinas asignadas y el total semanal de series, volumen y tiempo registrado. La meta semanal se define desde Inicio, se guarda en SQLite y se incluye en los respaldos. Importar un respaldo conserva una meta local ya definida.

Las estadísticas usan sesiones terminadas hasta el momento actual. El volumen suma peso × repeticiones únicamente de series realizadas. La meta semanal cuenta sesiones; el calendario permite ver los días entrenados. Un día sin rutina asignada no se presenta como si tuviera un entrenamiento previsto.

## Fuente elegida

Por elección del usuario se utilizan visuales libres de [Flow Exercise Dataset](https://github.com/ozansozuozgit/flow-exercise-dataset), revisión `961bb2739015da373daa43b960c28ee839fe93e6`.

- 1.257 ejercicios con tres cuadros SVG y secuencia animada; 67 con instrucciones únicamente.
- El generador comprueba correspondencia de identificador, nombre, equipo y músculo con el catálogo existente.
- Miniaturas estáticas en la biblioteca y en Inicio. Se abre el detalle para reproducir, pausar o avanzar una posición.
- La animación empieza por una acción del usuario y se detiene al salir de la pantalla o pasar a segundo plano.
- Carga bajo demanda desde la revisión fija del repositorio, mediante Expo Image y caché. No necesita clave de API ni cuenta.
- Hace falta conexión para la primera carga; la caché puede ser liberada por el sistema. No se promete disponibilidad permanente sin conexión de las imágenes. El catálogo y los registros locales no dependen de esa carga.

Son ilustraciones por cuadros, no los GIF del prototipo. No se reutilizan imágenes o GIF de Gym visual. Los avisos de licencia de Flow están en `mobile/third-party/flow-*`: dedicación CC0 para sus derechos sobre el arte y MIT para los datos. El proyecto de origen documenta que son ilustraciones generadas y todavía no revisadas profesionalmente; pueden omitir detalles de equipo o variantes. Su tiempo de animación no indica el ritmo de ejecución del ejercicio. Esa limitación debe revisarse antes de presentar los visuales como instrucción de técnica verificada.

## Mantenimiento

El índice local está en `mobile/src/data/visuals.json`. El script `mobile/scripts/prepare-visuals.mjs` lo regenera a partir de la revisión fija y conserva sus licencias. No modifica rutinas, sesiones ni los identificadores del catálogo. Cambiar de revisión requiere revisar de nuevo los visuales y su cobertura.

## Comprobado y pendiente

Se comprobó en una vista temporal de los componentes compartidos: renderizado, cambio de posición, reproducción y pausa; edición y persistencia de la meta semanal; selección de un día; y ancho de 320 px sin desborde global. Esa vista está fuera de App Gym y no es otro producto web.

Las pruebas de dominio y SQLite verifican los límites de semana, exclusión de sesiones futuras y series no realizadas, persistencia/importación de la meta y cobertura del índice visual. Falta validar el decodificador SVG, teclado y funcionamiento con conexiones lentas en el iPhone y en Android.
