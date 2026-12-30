# HANDOFF — Forge Gym

Documento actualizado el 5 de diciembre de 2026 a partir de los archivos locales y los registros de la entrega del 27 de noviembre de 2026.

## Ubicación y versión

| Elemento | Ubicación |
| --- | --- |
| Raíz para abrir en VS Code | C:\Users\carlo\OneDrive\Escritorio\App Gym |
| Código de la aplicación | C:\Users\carlo\OneDrive\Escritorio\App Gym\mobile |
| Este documento | C:\Users\carlo\OneDrive\Escritorio\App Gym\HANDOFF.md |
| APK actual | C:\Users\carlo\OneDrive\Escritorio\App Gym\apk\Forge-Gym-0.4.0-build4.apk |

La versión de la aplicación es **0.4.0**, compilación Android **4**. Está definida en los archivos de configuración y dependencias de la carpeta mobile. El package.json de la raíz conserva el número 0.2.0 y sirve como acceso a los comandos de mobile.

- [Versión web publicada](https://zenkaicharly.github.io/forge-gym/?v=0.4.0).
- [Descarga del APK 0.4.0](https://expo.dev/artifacts/eas/1aGci9NakL8DNQaqO-IAB7UXGWJ9qLzru6aJDQO6V5Q.apk).
- [Repositorio de publicación web](https://github.com/ZenkaiCharly/forge-gym).

La última publicación y los enlaces se verificaron durante la entrega del 27 de noviembre. Este handoff documenta el estado local revisado el 5 de diciembre.

## Qué hace la app

Forge Gym permite organizar y registrar entrenamientos de gimnasio desde Android, iPhone y navegador, con uso inicial como invitado y perfil local.

Incluye un catálogo de 1.324 ejercicios con búsqueda por nombre y grupo muscular, instrucciones, visuales libres, rutinas reutilizables, planes semanales independientes, registro de series, repeticiones y peso, notas, cronómetro, descansos e historial.

También incorpora metas con mediciones y gráficas, hábitos, rachas, recordatorios, compartir rutinas por enlace/QR/JSON, respaldo de datos, importación de rutinas desde PDF y personalización de la apariencia.

## Stack y arquitectura

- React Native 0.88.1 y React 19.3.
- Expo SDK 58, con el paquete expo declarado en la rama 58.1.
- TypeScript 6 y Expo Router para navegación.
- SQLite mediante expo-sqlite en las aplicaciones nativas.
- React Native Web y localStorage en navegador.
- Context de React y una cola de mutaciones en TrainingProvider. Los cambios se escriben antes de publicar el estado actualizado en la interfaz.
- react-native-svg para gráficas y QR, junto con qrcode-generator.
- expo-notifications para avisos locales nativos y expo-audio para sonidos de logros.
- expo-document-picker y expo-file-system para archivos.
- PDF.js, esbuild y una vista aislada con WebView/iframe para leer PDF localmente.
- expo-image, expo-image-picker y expo-image-manipulator para avatar, fondo e imágenes.
- Pruebas con node:test y SQLite incluido en Node. ESLint y TypeScript para verificaciones.
- EAS Build para APK firmado. GitHub Pages y GitHub Actions para la versión web.

La aplicación usa almacenamiento local por dispositivo. La cuenta opcional, el servidor y la sincronización remota pertenecen a etapas pendientes.

## Cómo correrla

### Preparación en Windows y VS Code

Usar Node.js 24, npm y la carpeta del proyecto. Las pruebas de SQLite necesitan la API de SQLite de Node.

Desde la raíz del proyecto, en PowerShell, instalar las dependencias con el lockfile y arrancar Expo.

~~~powershell
cd "C:\Users\carlo\OneDrive\Escritorio\App Gym"
npm run setup
npm start
~~~

También se puede trabajar directamente desde mobile.

~~~powershell
cd "C:\Users\carlo\OneDrive\Escritorio\App Gym\mobile"
npm ci
npm start
~~~

SQLite se incorpora a la app mediante Expo. El entorno actual funciona con las dependencias de Node y las bibliotecas incluidas en el proyecto.

### Teléfono durante el desarrollo

1. Mantener teléfono y computadora en la misma red.
2. Ejecutar npm start.
3. Abrir el QR con Expo Go compatible con SDK 58 o usar una compilación de desarrollo compatible con los módulos nativos instalados.
4. Para los testers de Android, instalar el APK firmado permite usar la app con el servidor de desarrollo apagado.
5. Para probar gratis en iPhone, abrir el enlace web en Safari. Puede añadirse a inicio desde el menú Compartir.

La compatibilidad física de todos los módulos de la versión 0.4.0 con Expo Go queda pendiente de comprobación. El proyecto permite generar una compilación de desarrollo mediante el perfil development de EAS.

### Navegador local

Desde mobile, iniciar Expo para web.

~~~powershell
npx expo start --web
~~~

Para generar el paquete web de producción destinado a la ruta /forge-gym/, ejecutar el script de exportación.

~~~powershell
npm run web:export
~~~

Los archivos se generan en mobile/dist. El script prepara index.html, 404.html, .nojekyll, el icono para iPhone y las licencias.

### Verificaciones de código

Desde la raíz del proyecto se puede ejecutar el conjunto de controles.

~~~powershell
npm run check
~~~

Desde mobile se pueden ejecutar por separado.

~~~powershell
npm run typecheck
npm run lint
npm test
npx expo-doctor@latest
~~~

Leer mobile/AGENTS.md antes de tocar APIs de Expo o React Native. Mantener las versiones compatibles con SDK 58 y usar npx expo install para añadir bibliotecas.

### Generar otro APK

Desde mobile, con acceso al proyecto Expo vinculado, usar el perfil preview.

~~~powershell
npx eas-cli@latest build --platform android --profile preview
~~~

EAS administra el número de compilación y la firma. La guía APK-PRUEBAS.md contiene las instrucciones de instalación y el recorrido para testers.

## Organización del código

| Carpeta o archivo dentro de mobile | Responsabilidad |
| --- | --- |
| src/app | Rutas, pantallas de navegación y layouts de Expo Router |
| src/screens | Interfaz de los módulos |
| src/ui | Controles compartidos, formularios, gráficas, visuales y lector PDF |
| src/state/TrainingProvider.tsx | Carga, persistencia, cola de cambios y preferencias |
| src/domain/training.ts | Estado, sesiones, validación y compatibilidad de respaldos |
| src/domain/weekly-plans.ts | Planes semanales, copias y selección para calendario |
| src/domain/pdf-routine.ts | Reconocimiento y validación del texto de rutinas |
| src/domain/achievements.ts | Logros de metas y rachas |
| src/storage | SQLite, adaptadores web y manejo de archivos/imágenes |
| src/notifications | Avisos nativos y adaptador web |
| src/data | Catálogo, instrucciones, visuales y frases |
| src/i18n.ts y src/locales/en.json | Cambio de idioma y traducciones |
| src/generated/pdf-reader.ts | Lector PDF generado y empaquetado |
| scripts/build-pdf-reader.mjs | Generación del lector PDF |
| scripts/export-web.mjs | Exportación para GitHub Pages |
| tests | Pruebas de reglas, respaldos y SQLite |
| app.json, app.config.js y eas.json | Configuración de plataformas, exportación y compilación |

## Qué está terminado

Estas funciones están implementadas. La validación registrada se detalla más abajo.

- Catálogo local, búsqueda por músculos principales/secundarios y filtros de equipo.
- Rutinas con días, ejercicios ordenados, series, repeticiones, peso, descanso y notas.
- Sesión independiente de la plantilla, checks por ejercicio y serie, guardado parcial, recuperación e historial.
- Cronómetro con pausa y vueltas, descanso por hora de finalización y consulta del registro anterior.
- Dashboard con frase aleatoria, calendario, estadísticas, meta semanal opcional, hábitos y rachas.
- Metas manuales y vinculadas a ejercicios, mediciones históricas y gráficas.
- Unidad de peso configurable entre kilos y libras.
- Compartir/recibir rutinas por enlace, QR y archivo JSON con revisión previa.
- Respaldos JSON, importación de versiones anteriores y migración del esquema SQLite.
- Planes semanales guardados como conjuntos independientes. Permiten crear, duplicar, copiar rutinas y activar un plan para el calendario.
- Importación local de PDF con revisión editable de ejercicios, días y prescripciones antes de guardar un plan semanal.
- Perfil local con nombre, avatar y fondo elegido por la persona.
- Tema claro/oscuro, cuatro colores de acento, modo simple y selector de español/inglés.
- Instrucciones originales en inglés para los 1.324 ejercicios.
- Sonidos y avisos de metas, comienzo de racha y bloques de siete días consecutivos. Recordatorios locales nativos configurables.
- APK Android 0.4.0 firmado y versión web 0.4.0 publicada.

## Validación registrada

Última entrega verificada el **27 de noviembre de 2026**.

- Se aprobaron **65 pruebas automatizadas**, incluidos casos de planes independientes, importación de PDF, conversiones, respaldos, logros y persistencia SQLite.
- TypeScript y ESLint terminaron correctamente.
- Expo Doctor informó **20/20 controles aprobados**, junto con una advertencia de red al consultar los módulos nativos.
- El lector PDF empaquetado extrajo un documento real de prueba de dos páginas con ejercicios, días, series, pesos en lb/kg y descansos.
- La compilación Android terminó en EAS. El APK pasó la verificación ZIP/CRC, contiene el paquete esperado y su certificado coincide con el APK 0.3.0.
- Se exportó el paquete JavaScript y los recursos para iOS.
- GitHub Actions publicó la web. Se comprobó que el HTML público coincide con la exportación y que responden los archivos de arranque.

La revisión visual de la versión 0.4.0 y las pruebas en teléfonos físicos siguen pendientes. Durante esa entrega el navegador integrado estuvo desconectado y la alternativa de Chrome agotó su autorización.

Los registros de esa entrega están en C:\Users\carlo\Documents\Codex\2026-10-29\escucha-x20\outputs. Esta tarea de documentación consultó esos registros y el código local.

## Qué falta

### Siguiente trabajo de QA

- Recorrer la versión 0.4.0 en Safari/iPhone y en el APK de Android.
- Revisar teclado, textos grandes, pantallas pequeñas, áreas seguras y superposiciones.
- Importar PDF reales de los usuarios, especialmente tablas, columnas y formatos diferentes al documento de prueba.
- Comprobar avatar/fondo con fotos reales, persistencia y límites de almacenamiento.
- Revisar la interfaz completa en inglés, incluidos textos dinámicos y mensajes de error.
- Comprobar sonidos, permisos, rachas y recordatorios con pantalla bloqueada y ahorro de batería.
- Verificar la actualización desde el APK 0.3.0 conservando los datos.
- Probar compartir rutinas entre Android y la versión web en iPhone.
- Completar la cobertura de visuales y comprobar su correspondencia con la ejecución del ejercicio.

### Pendientes de producto y mantenimiento

- Añadir cuenta opcional, respaldo remoto y sincronización cuando se defina esa etapa. PostgreSQL se consideró para un futuro servidor.
- Evaluar OCR si se necesita importar PDF escaneados.
- Definir una distribución nativa de iOS si más adelante se dispone de los requisitos de Apple. La ruta gratuita de pruebas acordada es la web.
- Respaldar y versionar el código fuente de mobile en un remoto. Al revisar este handoff, su Git está en master, presenta cambios pendientes y carece de remoto configurado.
- Actualizar README.md, RUTA-DEL-PROYECTO.md y el número del package.json de la raíz para reflejar la versión actual.
- Revisar las alertas transitivas de dependencias antes de otra distribución, usando las correcciones compatibles con el SDK.

## Bugs conocidos y limitaciones

### Errores confirmados en los archivos

- Quedan errores de codificación en algunos mensajes del lector PDF y de selección de imágenes. Aparecen textos como Import?, peg?, contrase?a y peque?a en scripts/build-pdf-reader.mjs y src/storage/profile-images.ts. Corregir los textos fuente y regenerar el lector con npm run pdf:reader.
- El README y la hoja de ruta conservan números y descripciones de etapas anteriores. Para la versión 0.4.0, consultar este handoff y los archivos de configuración de mobile.

### Límites actuales

- El importador necesita texto seleccionable. Ante un PDF escaneado se puede pegar el texto de la rutina.
- La lectura está limitada a 10 MB, 40 páginas y 120.000 caracteres. El guardado admite hasta 14 rutinas por plan y 100 ejercicios por rutina.
- El reconocimiento de ejercicios ambiguos requiere selección manual. Cuando faltan datos se propone peso 0 y descanso de 60 segundos, visibles en la revisión.
- La web muestra avisos y reproduce sonidos de logros mientras está abierta. Los recordatorios del sistema están implementados para la app nativa.
- Los visuales libres cubren 1.257 ejercicios. Los 67 restantes conservan las instrucciones. La primera descarga de visuales necesita conexión y la caché puede liberarse.
- Los datos del navegador y los de la app instalada se guardan por separado. Cambiar de dispositivo u origen web requiere exportar/importar un respaldo.
- Algunos enlaces compartidos usan el esquema forgegym://. En el navegador o Expo Go se pueden recibir pegándolos dentro de la pantalla Recibir rutina.
- Los campos que requieren confirmación pueden perder cambios pendientes al forzar el cierre antes de guardar.
- La entrega de avisos y el sonido dependen también de permisos, volumen y configuración del sistema.

Las cuestiones de QA pendientes deben reproducirse antes de registrarlas como fallos confirmados de interfaz o de ejecución en dispositivos.

## Decisiones importantes

- Mantener un cliente compartido para Android, iOS y web. Los archivos .web.ts/.web.tsx adaptan almacenamiento, archivos y capacidades del navegador.
- Mantener el uso como invitado. El perfil se guarda localmente.
- Conservar los pesos internamente en **kg**. La unidad elegida controla presentación y edición. La conversión usa 1 lb = 0,45359237 kg.
- Guardar cada sesión como una instantánea independiente. Editar una rutina conserva los registros históricos.
- Guardar los conjuntos semanales por separado de las rutinas individuales. Al activar un plan, el calendario y los recordatorios de entrenamiento usan sus días.
- Interpretar la racha como días consecutivos de entrenamiento. Los avisos semanales se celebran cada siete días consecutivos.
- Guardar preferencias, perfil, planes y logros con los extras del estado. SQLite mantiene el esquema v2 y la importación admite respaldos anteriores.
- Conservar la base nativa forge-gym.db y la clave web forge-mobile-preview-v1 para mantener los datos existentes.
- Ejecutar la lectura del PDF en el dispositivo, con PDF.js y reglas de reconocimiento, y exigir revisión antes de guardar.
- Conservar las imágenes personales en formatos de imagen validados y datos locales. Se redimensionan para avatar y fondo y se incluyen en los respaldos.
- Usar las ilustraciones libres de Flow Exercise Dataset, con revisión fija y licencia CC0. Los datos del catálogo se atribuyen a exercises-dataset y su licencia MIT.
- Mantener Android package com.zenkaicharly.forgegym y la firma existente para permitir actualizar los APK conservando datos.
- Mantener el proyecto Expo @zenkaicharly/forge-gym, con projectId b36b81d3-36b2-496d-9cea-0dd7257c1703. EAS administra las credenciales de firma.
- Mantener la publicación web bajo /forge-gym/. app.config.js activa ese prefijo cuando FORGE_WEB_EXPORT vale 1.
- Regenerar src/generated/pdf-reader.ts mediante npm run pdf:reader al cambiar el lector o actualizar PDF.js.

## Cómo se publica la web actualmente

El repositorio ZenkaiCharly/forge-gym contiene el ZIP de la web exportada y el workflow de GitHub Pages. Los fuentes principales se encuentran en la carpeta local mobile.

1. Ejecutar npm run web:export desde mobile.
2. Empaquetar el contenido de dist desde su raíz, incluyendo .nojekyll, _expo y assets.
3. Actualizar el ZIP en el repositorio de publicación.
4. Si cambia el nombre del ZIP, actualizar también .github/workflows/forge-gym-pages.yml.
5. Publicar el commit en main y comprobar la ejecución de GitHub Actions y el enlace público.

El workflow de la entrega actual usa Forge-Gym-0.4.0-GitHub-Pages.zip. Subir cambios de código local por sí solo requiere generar de nuevo el paquete web para actualizar ese despliegue.

