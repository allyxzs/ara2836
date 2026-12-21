# Contributing to ARA 2836 — Archaeologist of Castles

Thank you for improving this local-first, trilingual (EN/PT/ES) archaeologist of castles. Contributions in any of the three languages are welcome; check terms such as stratigraphy, context, earthwork and spolia against local usage.

## Ground rules
- **Local-first:** core features must work from `index.html` with no account, tracking or network calls. Site notes stay in the browser; never commit real findspot coordinates of unprotected sites.
- **i18n parity:** every user-visible string lands in EN, PT and ES together. Keep the three READMEs and the `docs/guide.md` sections in step.
- **Evidence discipline:** separate observation, inference and speculation. Dating claims need a context and a reason; a coin dates its layer, not the wall above.
- **Ethics:** guidance must put permissions, protected status and finds reporting before any digging or metal detecting.
- **Small, focused commits** in the imperative.

## Before you push
1. Run `node tests/run.mjs` (Node 20, matching CI); it must pass cleanly.
2. Open `index.html` and switch through EN/PT/ES checking labels and overflow.
3. If workflows changed, confirm CI and Pages still parse and Pages deploys via GitHub Actions.
4. Update `CHANGELOG.md` under Unreleased.

## Reporting problems
Include the site type, language, browser, expected versus actual behaviour, and for archaeological errors the evidence that contradicts the agent. Do not include personal data or sensitive site locations.

## Português
Rode `node tests/run.mjs`, mantenha paridade EN/PT/ES, preserve o local-first e nunca publique coordenadas de sítios desprotegidos. Separe observação, inferência e especulação e coloque permissões e comunicação de achados antes de qualquer escavação.

## Español
Ejecute `node tests/run.mjs`, mantenga la paridad EN/PT/ES, preserve el local-first y nunca publique coordenadas de sitios desprotegidos. Separe observación, inferencia y especulación y ponga permisos y comunicación de hallazgos antes de cualquier excavación.
