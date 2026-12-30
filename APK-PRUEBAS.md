# Forge Gym — pruebas en Android

**Versión 0.4.0, compilación 4, generada el 27 de noviembre de 2026.**

[Descargar APK](https://expo.dev/artifacts/eas/1aGci9NakL8DNQaqO-IAB7UXGWJ9qLzru6aJDQO6V5Q.apk) · [Compilación en Expo](https://expo.dev/accounts/zenkaicharly/projects/forge-gym/builds/53695f4d-02c9-40ad-b940-c420e1d8945b)

Archivo local `apk/Forge-Gym-0.4.0-build4.apk` (136.35 MiB).

El perfil `preview` de EAS genera un APK firmado que se instala como una aplicación independiente. No necesita Expo Go, una cuenta para el usuario ni el servidor de VS Code encendido. Esta etapa sirve para probar con amigos; no publica la app en Google Play.

## Instalar

1. Abrí en Android el enlace de instalación que compartimos y descargá el APK.
2. Abrí el archivo y elegí Instalar. Si Android lo solicita, permití instalar desde el navegador o la aplicación desde donde abriste ese archivo.
3. Abrí Forge Gym. La primera instalación empieza con los registros vacíos.

Cada teléfono guarda sus propios datos. Si ya habías usado la app en Expo Go, exportá un respaldo desde Mis datos e importalo en Forge Gym: los datos de Expo Go no se transfieren automáticamente a otra aplicación.

## Recorrido para tus amigos

1. Crear una rutina, elegir días y agregar dos ejercicios con series, repeticiones, peso y notas de varias líneas.
2. Empezar el entrenamiento; marcar una serie y el check del ejercicio, cambiar un peso y añadir otro ejercicio durante la sesión.
3. Guardar y salir; cerrar y volver a abrir la app. Confirmar que se conservaron lo registrado y las notas.
4. Usar pausa, reanudar, vueltas y descanso; probar qué ocurre al bloquear el teléfono y volver.
5. Finalizar y revisar el entrenamiento en Progreso; abrir sus notas y pesos. La plantilla debe conservar sus valores previstos.
6. Crear una meta y registrar una medición; crear un hábito, marcarlo y consultar sus días.
7. Activar avisos solo si se quieren probar; revisar su entrega con la app abierta y bloqueada.
8. Compartir una rutina por enlace, QR y archivo; recibirla en otro teléfono y comprobar que sus notas son opcionales.
9. Exportar un respaldo e importarlo; comprobar que no duplica registros.
10. Revisar navegación, botón Atrás, teclado, tamaño grande de letra y barra inferior.
11. Buscar «espalda», «glúteos» y «brazos» en Ejercicios y revisar los músculos de los resultados.
12. Cambiar la unidad, el tema y el modo simple en Ajustes. Guardar un peso en libras, volver a kilos y confirmar la conversión.
13. Completar un entrenamiento, revisar la gráfica de Progreso y registrar una medición en Mis metas.
14. Importar un PDF con texto seleccionable, revisar cada ejercicio y guardar el plan semanal. Verificar los días en el calendario al activarlo.
15. Copiar una rutina a una semana, editarla y confirmar que la rutina individual conserva sus datos.
16. Cambiar el nombre, avatar, fondo, color e idioma en Ajustes. Probar el sonido y los avisos de metas y rachas.

El catálogo y los registros son locales. Las ilustraciones libres necesitan conexión para descargarse la primera vez y luego usan la caché del teléfono; el sistema puede liberar esa caché.

Para reportar un problema: nombre/modelo del teléfono, versión de Android, pantalla, pasos para reproducirlo y captura si ayuda.

## Crear otro APK desde VS Code

En PowerShell:

```powershell
cd "C:\Users\carlo\OneDrive\Escritorio\App Gym\mobile"
npx eas-cli@latest build --platform android --profile preview
```

El proyecto está vinculado a `@zenkaicharly/forge-gym`. El identificador de Android es `com.zenkaicharly.forgegym`; el esquema de enlaces es `forgegym`. EAS administra el número de compilación y lo incrementa automáticamente.

Para actualizar, instalá el nuevo APK sobre la app existente usando el mismo identificador y firma. Eso permite conservar los datos. Exportar un respaldo antes de probar una actualización facilita recuperar los registros si hiciera falta. Desinstalar la app elimina los datos locales.

## Probar en iPhone

Abrí [Forge Gym 0.4.0](https://zenkaicharly.github.io/forge-gym/?v=0.4.0) en Safari. Para dejar un acceso junto a tus apps, usá Compartir, Agregar a inicio y Abrir como app web. El perfil y los registros se guardan en el navegador del dispositivo. La beta web funciona con el equipo de desarrollo apagado.

## Referencias

- [APK con EAS](https://docs.expo.dev/build-reference/apk/)
- [Distribución interna](https://docs.expo.dev/build/internal-distribution/)
- [Primera compilación](https://docs.expo.dev/build/setup/)
- [TestFlight](https://docs.expo.dev/submit/ios/)


## Comprobación de esta entrega

Se aprobaron 65 pruebas de dominio, PDF, respaldos y SQLite, los controles de TypeScript y ESLint, y los 20 controles de Expo Doctor. El lector PDF empaquetado extrajo dos páginas de prueba conservando días, series, repeticiones, libras y kilos. La compilación Android terminó en Expo y también se exportó el paquete JavaScript de iOS. La descarga pasó la comprobación de integridad ZIP y su certificado coincide con el APK 0.3.0.

La revisión visual y el recorrido en teléfonos Android e iPhone físicos quedan pendientes. El navegador integrado de la sesión no estuvo disponible para hacer la prueba visual. Los PDF escaneados requieren una versión con texto seleccionable o pegar su texto. En la web, los avisos de logros se muestran con la página abierta. Los recordatorios del sistema están disponibles en la app instalada.
