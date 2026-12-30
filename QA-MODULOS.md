# QA de módulos y textos — Forge Gym

Revisión terminada el 31 de octubre de 2026. Proyecto: `C:\Users\carlo\OneDrive\Escritorio\App Gym\mobile`.

## Cambios

- Se unificaron mensajes y acciones en español con voseo. Los estados iniciales de rutinas, metas, hábitos y progreso explican qué hacer y conservan sus accesos principales.
- Todas las zonas del cuerpo, músculos y equipos del catálogo tienen etiquetas en español. La búsqueda reconoce esas etiquetas, incluidas las que antes aparecían solo en inglés. Se conservan los nombres originales de los ejercicios.
- Los filtros indican su estado abierto/cerrado. Una búsqueda sin resultados ofrece borrar el texto o limpiar los filtros.
- Rutinas muestra crear y recibir desde el primer uso. El editor se abre al elegir crear; el acceso de Inicio abre directamente ese formulario.
- Metas distingue peso corporal, carga y repeticiones en sus campos. Registrar avance, editar, consultar mediciones y eliminar siguen disponibles. El progreso tiene un nombre accesible.
- Hábitos usa el mismo nombre en crear, editar y guardar. El check expresa Completar/Desmarcar y su estado; se quitó la repetición del mensaje de notificaciones.
- Compartir usa Incluir notas, Revisar enlace y cantidades en singular/plural. El aviso de copiado corresponde al enlace actual y se retira si se cambia su contenido.
- Mis datos permite elegir un respaldo, revisar sus cantidades y confirmar o cancelar antes de combinarlo con los registros locales. Los errores aparecen en la pantalla con indicaciones en español. Un archivo de rutina elegido como respaldo indica cómo abrirlo correctamente.
- El cronómetro distingue Sin iniciar, En marcha y En pausa, con Iniciar/Pausar/Reanudar. Se corrigió un recorte real de Reanudar: ahora la acción principal ocupa una fila, con Vuelta y Reiniciar debajo.
- Se ajustaron cantidades y unidades; el historial muestra el horario de inicio y fin, e incluye la fecha inicial si la sesión cruza de día.
- Un error al cargar los datos ofrece reintento visible y conserva los detalles técnicos en una sección desplegable.

No se cambió el esquema SQLite ni se añadieron dependencias. Se conservan rutinas, series, pesos, notas, cronómetro, metas, hábitos, avisos, visuales y archivos compatibles.

## Comprobaciones

- 54 pruebas automáticas aprobadas; cero fallos. Incluyen dominio, SQLite, independencia de notas e historial, checks, incorporación de ejercicios, compartir, rachas, etiquetas del catálogo y mensajes de respaldo.
- TypeScript y ESLint aprobados sobre el código final.
- Exportación Hermes iOS y Android completada. Esto comprueba el empaquetado del código; no es una instalación física ni una publicación.
- Vista temporal de los componentes compartidos, fuera del proyecto móvil, con datos ficticios. Se revisaron anchos de 320 y 390 píxeles.
- Se revisaron Inicio, Rutinas vacías y su formulario, Progreso vacío, Metas, formulario de meta, Hábitos, formulario de hábito, Biblioteca, Mis datos, Compartir, Recibir y Cronómetro.
- Buscar «barra hexagonal» devolvió «trap bar deadlift» con su etiqueta traducida; una consulta inexistente mostró recuperación.
- Un respaldo ficticio mostró 1 rutina, 0 entrenamientos, 1 meta y 1 hábito antes de confirmar. La importación finalizó y la rutina apareció con su prescripción y notas. Un JSON dañado produjo un error en español sin un diálogo bloqueante.
- Copiar una rutina mostró Enlace copiado/Copiar de nuevo; al cambiar Incluir notas, volvió a ofrecer Copiar enlace.
- Recibir ofrece enlace, QR y archivo con controles completos a 320 píxeles. Un enlace ajeno se rechazó en la pantalla sin abrir otra dirección.
- Marcar un hábito mostró el check y Desmarcar, con su día registrado.
- Registrar una medición de 10 repeticiones sobre un punto inicial de 8 y objetivo de 12 mostró 50% y conservó ambas mediciones.
- El cronómetro pasó por Sin iniciar → En marcha → En pausa; se comprobó la etiqueta Reanudar y la distribución corregida de sus acciones. A 320 píxeles, el botón principal mide 250,4 píxeles y tanto el icono como todo el texto quedan dentro de sus límites.

## Pendiente en teléfonos

Verificar con iPhone y Android: teclado real, letra grande del sistema, áreas seguras, cierre animado de hojas, confirmaciones nativas, selector de archivos, menú de compartir, escaneo de cámara y entrega de avisos en segundo plano. No se habilitaron cámara ni notificaciones durante esta revisión de escritorio.

## Evidencia

En la carpeta de entrega `C:\Users\carlo\Documents\Codex\2026-10-29\escucha-x20\outputs`:

- `Pruebas-modulos-pulidos.txt`
- `TypeScript-modulos-pulidos.txt` y `ESLint-modulos-pulidos.txt` — vacíos al no haber errores; códigos de salida verificados.
- `Exportacion-modulos-pulidos.txt`
- `Modulos-respaldo-previa.jpg`, `Modulos-metas.jpg` y `Modulos-cronometro.jpg`.
- `Modulos-antes-pulir.zip` — copia previa de fuentes y pruebas.

La vista temporal y sus datos son solo de QA; los cambios que se usan desde VS Code están en la carpeta App Gym acordada.
