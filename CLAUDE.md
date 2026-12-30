# Zenkai Gym (antes Forge Gym · App Gym)

<!-- Mantené este archivo CORTO (<100 líneas): se envía en cada mensaje y cuesta tokens siempre.
     Lo que sea de un solo flujo va en una skill (.claude/skills/), no aquí. Estado detallado: HANDOFF.md. -->

## Qué es
App para organizar y registrar entrenamientos de gimnasio: rutinas, planes semanales, sesiones, historial, metas, hábitos y logros. Funciona en Android y web (iPhone vía Safari). No tiene servidor ni cuenta: los datos quedan en el dispositivo. Versión 0.5.0 (build Android automático en EAS). La versión real está en `mobile/package.json` y `mobile/app.json`.

## Stack
Expo SDK 58 · React Native 0.88 · React 19.3 · TypeScript 6 · Expo Router · SQLite (`expo-sqlite`) en nativo y `localStorage` en web · Context con cola de mutaciones (`TrainingProvider`) · i18n propio (es-CR / en-US) · pruebas con `node:test` (Node 24).

## Comandos (desde la raíz; son atajos hacia `mobile/`)
- Instalar: `npm run setup`
- Correr: `npm start` · web: `cd mobile; npx expo start --web`
- Verificar todo: `npm run check` (typecheck + lint + test)
- Por separado: `npm run typecheck` · `npm run lint` · `npm test`
- Lector PDF: `cd mobile; npm run pdf:reader` · Web: `cd mobile; npm run web:export`
- APK: `cd mobile; npx eas-cli@latest build --platform android --profile preview`

## Estructura (`mobile/src/`)
- `app/`: solo rutas de Expo Router; reexportan las pantallas de `screens/`.
- `screens/`: la UI de cada pantalla.
- `ui/kit.tsx`: componentes base (Page, Card, Button, Field, Disclosure…) y el tema (`useAppTheme()` → `{ s, colors }`). Usalo siempre; no hardcodees colores ni tamaños.
- `state/TrainingProvider.tsx`: estado global. Los datos se cambian solo con `mutate(fn)`.
- `domain/`: lógica pura y tipos (`training.ts`). Sus pruebas van en `mobile/tests/`.
- `storage/`: SQLite (esquema v2) y adaptadores `*.web.ts`.
- `notifications/`, `data/` (catálogo de ejercicios), `i18n.ts` + `locales/en.json`.
- No leer salvo que haga falta (son grandes o generados): `data/exercises.json`, `data/visuals.json`, `generated/pdf-reader.ts`.

## Reglas del proyecto
- Responde en español, breve.
- TypeScript estricto, componentes funcionales, sin `any`.
- No instales dependencias nuevas sin preguntar. Si se aprueban, usá `npx expo install` y consultá las docs de Expo v58 (ver `mobile/AGENTS.md`). No crees ni edites `ios/` ni `android/`.
- La lógica de negocio va en `src/domain/` con su prueba; las pantallas se mantienen delgadas.
- Los textos visibles van en español con voseo (es-CR) y dentro de `t()`. La traducción se agrega a `locales/en.json`.
- Los pesos se guardan siempre en kg; la unidad elegida solo cambia cómo se muestran.
- Las sesiones son copias fijas: editar una rutina no cambia el historial.
- No cambies `forge-gym.db`, la clave web `forge-mobile-preview-v1`, el esquema v2, el package `com.zenkaicharly.forgegym` ni la firma EAS. Se perderían datos o actualizaciones.
- `src/generated/pdf-reader.ts` se genera solo: editá `scripts/build-pdf-reader.mjs` y corré `npm run pdf:reader`.
- Antes de dar algo por terminado, corré `npm run check`.
- Al empezar una sesión, si existe `docs/PROGRESO.md`, leelo primero. Para más contexto, ver `HANDOFF.md`.

# Compact instructions
Al compactar, conservá: tarea actual, archivos modificados, decisiones tomadas, errores pendientes. Descartá salidas de comandos y archivos leídos completos.
