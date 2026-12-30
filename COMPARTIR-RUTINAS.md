# Compartir y recibir rutinas

No requiere cuenta ni servidor. En Rutinas, abrí un plan con ejercicios y elegí **Compartir rutina**. Podés mostrar su QR, copiar el enlace, abrir el menú del teléfono o compartir un archivo JSON.

El plan incluye los ejercicios en su orden, series, repeticiones, pesos, descansos y días. Las anotaciones se incluyen solo si activás **Incluir notas**. El enlace no contiene historial, metas, hábitos, identificadores locales ni datos de una cuenta. Cualquiera que tenga el enlace puede leer el plan; compartí las notas solo si querés que las reciba esa persona.

## Recibir

1. Abrí **Rutinas → Recibir rutina**.
2. Pegá el enlace y tocá **Revisar enlace**, elegí **Escanear QR** o abrí el archivo recibido.
3. Revisá el nombre, las series, los pesos, los días y las notas en la vista previa.
4. Tocá **Guardar copia**. La rutina queda lista para editar o entrenar.

Una importación idéntica abre la copia existente. Un plan cambiado crea otra copia, sin reemplazar tus ajustes ni tu sesión en curso. El QR nunca abre ni descarga direcciones ajenas; solo interpreta el formato de Forge. El permiso de cámara se pide al tocar Escanear QR, sin pedir acceso al micrófono.

## Expo Go y app instalada

- En **Expo Go**, usá el escáner dentro de Forge o pegá el enlace en Recibir rutina. El QR del servidor Expo sirve para abrir el proyecto; el QR de una rutina sirve para recibir su plan. Son distintos.
- En una **compilación instalada de Forge**, el esquema `forgegym://import?data=…` también permite entrar directamente a la vista previa desde un enlace compatible. Los navegadores y aplicaciones de mensajería pueden tratar estos enlaces de formas distintas; copiar/pegar y el escáner interno siguen disponibles.
- No hay dominio HTTPS, página pública, enlaces cortos, sincronización ni publicación en tiendas en esta etapa. Agregar un esquema o un módulo nativo exige recompilar una development build existente; Expo Go ya incluye los módulos usados en SDK 58.

El enlace lleva una copia del plan al momento de compartirlo: no cambia si luego editás tu rutina. Se genera en el dispositivo y no caduca por una sesión o cuenta. Una futura versión deberá mantener la compatibilidad con este formato para seguir leyéndolo.

## Límites y comprobaciones

Formato `forge.routine`, versión 1, texto UTF-8 codificado en base64url. Solo se aceptan ejercicios del catálogo instalado y prescripciones dentro de los límites de la app. Hasta 100 ejercicios, 60 caracteres en el nombre y 2.000 por anotación. El archivo tiene un límite de 1 MB y el enlace de 8.000 caracteres. El QR se muestra hasta 1.800 caracteres; para planes más largos se ofrece enlace o archivo, sin truncar su contenido.

Las pruebas cubren Unicode, notas opcionales, duplicados, límites, rechazo de enlaces ajenos, prescripciones inválidas e independencia del historial. Un QR generado fue leído por un decodificador independiente (jsQR). Falta completar el recorrido físico entre iPhone y Android: cámara, menú de compartir, portapapeles, archivos y entrada directa al enlace en una compilación instalada.
