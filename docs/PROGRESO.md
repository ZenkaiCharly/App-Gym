# Progreso — 2026-12-05

## En qué estamos
Arreglos de PDF y de personalización en web: hechos y publicados en GitHub Pages (commit 79f3c34 en ZenkaiCharly/forge-gym). **Falta el APK de Android** (nuevo build EAS), pendiente de que el usuario lo pida.

## Hecho en esta sesión
- PDF en gris: el selector acepta cualquier archivo y valida `%PDF-` → `src/storage/pdf-file*.ts`, `src/screens/ImportPdf.tsx`
- Lector de rutinas más flexible ("4 series de 12", varios días, rangos "Lunes a viernes", nombre y series en dos líneas, grupos musculares sin día, "Sin día: X") → `src/domain/pdf-routine.ts`
- Exportar plan o rutina a PDF (generador propio, sin dependencias); el plan exacto va en `/Keywords` como código FG1 y se reimporta tal cual → `src/domain/pdf-export.ts`, `routine-sharing.ts` (planCode/parsePlanCode), `scripts/build-pdf-reader.mjs` (regenerado), `WeeklyPlan.tsx`, `ShareRoutine.tsx`, `backup-files*.ts`
- Web: guardado en IndexedDB (durabilidad estricta) + copia en localStorage con fecha; gana la más nueva → `src/storage/repository.web.ts`
- "Recibir rutina → Abrir archivo de rutina" filtraba solo JSON (PDF en gris): ahora acepta todo y un PDF lleva a `/import-pdf`; botón "Importar rutina en PDF" en Rutinas y Recibir rutina → `ReceiveRoutine.tsx`, `Routines.tsx`, `backup-files*.ts` (publicado en commit e47d580)
- Textos mal codificados corregidos en el lector PDF y en ImportPdf ("D?as").
- Skill ponytail instalada en `.claude/skills/ponytail/` (solo SKILL.md, sin los hooks del plugin).
- `npm run check`: 67 pruebas OK, tipos y lint OK.

## Ronda 2 (publicada en commit cd98c1a)
- Importar PDF solo desde Rutinas → Recibir rutina (quitado de Rutinas y Planes semanales).
- Metas de carga/repeticiones: registrar series, reps y peso (unidad del usuario, guardado en kg); una meta de reps puede empezar en 0 → `domain/habits.ts` (goalSetSample), `training.ts` (GoalSample), `ui/GoalEditor.tsx`, `screens/Goals.tsx`
- Modo simple para adultos mayores: tema grande (`ui/kit.tsx`), solo 3 pestañas, entrenamiento paso a paso (`screens/SimpleSession.tsx`, con deshacer y descartar), Inicio mínimo con "Más".
- Revisión con agentes: 7 hallazgos confirmados y corregidos. `npm run check`: 70 pruebas OK.

## Ronda 3 (publicada en commit cd98c1a)
- Nombre visible "Zenkai Gym" (app.json `name`, textos, PDF, citas). Se mantienen package, slug `forge-gym`, scheme `forgegym`, BD, clave web, IndexedDB `forge-gym` y ruta `/forge-gym/` de Pages.
- Grados de fuerza estilo JJK (Grado 4 → 3 → 2 → 1 → Grado especial): 1RM Epley de la mejor serie ÷ peso corporal, en press de banca, sentadilla, peso muerto y press militar (barra y mancuernas; mancuerna = peso de una, ×2,5) → `domain/ranks.ts`, `screens/Ranks.tsx` (ruta `/ranks`), tarjeta en Inicio, enlace en Perfil. Peso corporal opcional en el perfil (`bodyWeightKg`) o, si falta, la última medición de una meta de peso.
- Bugs: textos pegados sin espacio ("Serie1", "3rutinas", "1de3completados"…), ~90 textos/errores sin traducción al inglés, "¿Cómo te llamás?" y "pequeña" mal codificados, versión fija en "Sobre". Prueba `tests/i18n-keys.test.mjs` evita que vuelva a pasar.
- `npm run check`: 77 pruebas OK.

## Siguiente paso concreto
1. Probar en iPhone (desde el ícono de inicio) y en Android: elegir PDF, exportar plan, cambiar tema y cerrar/abrir.
2. APK 0.5.0 (build 5) listo: https://expo.dev/artifacts/eas/b1r32VX9sjrSAtglugUbFLDqHenQjQ8q_3NVCoOaN50.apk — probarlo instalándolo encima del anterior.

## Pendientes / bugs conocidos
- Sin probar en dispositivo real: selector de PDF, compartir PDF (expo-sharing) y persistencia IndexedDB en iOS.
- La causa de la pérdida de personalización en iOS es la más probable (localStorage no llega a disco al cerrar la app de inicio), no confirmada.
- (Resuelto en ronda 3) textos mal codificados de perfil.
- i18n: textos fuera de `t()` (Session, History, ExerciseVisual). Versión "0.4.0" escrita a mano en `Backup.tsx`.
- `src/` no está en git: no hay historial de estos cambios.

## Decisiones tomadas (y por qué)
- Se reutilizó el mismo ZIP `Forge-Gym-0.4.0-GitHub-Pages.zip` (sin subir versión) para no tocar el workflow de Pages.
- El código del plan va en `/Keywords` porque PDF.js 6 ya no expone claves personalizadas del Info.
- Los PDF exportados por Forge saltan los límites de 40 páginas / 120 000 caracteres (se leen por el código, no por el texto).

## Archivos clave
- `mobile/src/domain/pdf-routine.ts` — lector de texto de rutinas
- `mobile/src/domain/pdf-export.ts` — generador de PDF
- `mobile/src/storage/repository.web.ts` — guardado web
- `mobile/tests/weekly-pdf-profile.test.mjs` — pruebas de PDF

## Ronda 4 (sin publicar)
- Duelo en vivo con Firebase (proyecto `zenkai-gym`, plan Spark, Auth anónimo) → `domain/duel.ts`, `storage/duel.ts`, `screens/Duel.tsx`, `ui/DuelViews.tsx`, reglas en `firestore.rules` (hay que pegarlas en la consola).
- Animaciones: entrada de tarjetas, botón al tocar, enfrentamiento VS, ranking que se mueve (`ui/motion.ts`).
- Publicado en web: commit f07bd91 (duelo). La copia de publicación ahora es scratchpad/pub2; el ZIP es `dist/` comprimido con rutas "/".
- Publicado en web (commit 238251e): marcador, barras, transiciones, celebración de grado, récords (`/records`), discos por lado y misiones con nivel (`domain/records.ts`, `plates.ts`, `missions.ts`). 84 pruebas OK. Falta APK.
- Falta: probar el duelo con dos teléfonos y ver las animaciones en pantalla.
- Sin publicar: estética "hechicería oscura" en toda la app (tema violeta, letra `assets/fonts/ShipporiMincho`, insignias `ui/GradeEmblem.tsx`), pestaña Grados con botón flotante de duelo, Inicio sin metas/hábitos/duelo, última sesión en Rutinas, Ejercicios se abre desde Rutinas.
- Sin publicar: limpieza visual (tarjetas sin borde, sin animación de entrada en títulos/tarjetas, Grados compacto con detalle al tocar, Inicio sin frase ni foto y con la racha dentro de "Tu semana", misiones plegadas). Siguiente: publicar web cuando el usuario diga; barra de pestañas "Más" en discusión.

## Ronda 5 — 2026-12-25 (versión 0.6.0)
- Publicado en web (commit 6302a67): estética, Grados, limpieza visual y arreglo de "Ver ejercicios" (Ejercicios pasó al stack; las pestañas se ocultan con `display:'none'`, no con `href:null`).
- APK 0.6.0 (build 7), sin los sonidos nuevos: https://expo.dev/artifacts/eas/y5p38FHy5U2vLLXUlF_KCnB-wj5p9PhppTePErw2Mls.apk
- Sin publicar: sonidos estilo pelea japonesa (`ui/sound.ts`, `mobile/scripts/build-sounds.py`), aprobados por el usuario. 84 pruebas OK.
- Publicado en web (commit 4f57ab0): sonidos, colores de grados sin azul/verde y títulos en Barlow Condensed (reemplaza a Shippori Mincho). APK 0.6.0 build 8 lanzado.
- APK 0.6.0 build 8 listo (sonidos, colores y letra nuevos): https://expo.dev/artifacts/eas/tp0a33bErWCYmyDol9juvbrVUAg1C2zkW-sKjyjEVgU.apk
