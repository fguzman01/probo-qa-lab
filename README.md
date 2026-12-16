# Probo QA Lab

Laboratorio de **QA AI-First**. Se construyen dos cosas a la vez:

1. **Un sistema QA AI-First (objetivo principal):** agentes y skills de Claude Code que hacen el trabajo de un QA Engineer de punta a punta: analizar historias de usuario, diseñar casos, automatizar tests, analizar resultados y reportar bugs.
2. **Probo (la app):** una app web de gestión de pruebas con IA, hecha desde cero. Es el **sistema bajo prueba** sobre el que trabajan los agentes y, a futuro, un **producto**: la cara visible de esos mismos agentes para otros QA.

Los agentes testean Probo, y Probo termina ofreciendo lo que hacen los agentes.

> **Para una IA que llega a este repo:** este README es el mapa. Te dice qué es cada cosa, dónde está, en qué orden leerla y cómo se trabaja acá. La sección [Estado actual](#estado-actual) tiene fecha: verificala con `git log` y `gh` antes de asumirla.

---

## Principio rector

**La IA propone, el QA decide.**

- **Claude y los agentes producen todo:** código de la app (front, API, tests unitarios), análisis de HUs, casos de prueba, tests Playwright, análisis de fallas y reportes de bugs.
- **Felipe** (PO y QA senior, ~12 años en QA Automation) **orquesta, revisa y aprueba**: prioriza, responde las dudas de las HUs, cura los casos, revisa los PRs y aprueba el paso a prod.
- Nada se da por terminado sin validación humana. Todo cambio llega por **PR** con una explicación breve de qué se hizo y por qué.

---

## Cómo orientarte (orden de lectura)

| # | Archivo | Qué te da |
|---|---|---|
| 1 | [`CLAUDE.md`](CLAUDE.md) | Instrucciones para Claude: roles, forma de colaborar, convenciones, stack. **Leelo siempre.** |
| 2 | [`docs/vision.md`](docs/vision.md) | Por qué existe el proyecto, alcance del MVP y roadmap de Probo |
| 3 | [`docs/metodologia.md`](docs/metodologia.md) | Ciclo del sprint (10 etapas), Definition of Ready/Done, plantillas de HU, bug y sprint |
| 4 | [`docs/sistema-qa-ai.md`](docs/sistema-qa-ai.md) | Agentes y skills: cuáles hay, qué hacen y cuándo se construyen |
| 5 | [`docs/epicas.md`](docs/epicas.md) | Épicas E1-E6 del MVP y decisiones de producto |
| 6 | [`docs/sprints/`](docs/sprints/) | Historial: qué se hizo, notas del día a día, bugs, retro. **Es la memoria del proyecto.** |
| 7 | [`docs/arquitectura/`](docs/arquitectura/) | Diseño técnico aprobado: `modelo-datos.md`, `api.md`, `ia.md`, `pipeline.md` |
| 8 | [`docs/historias/`](docs/historias/) | HUs `HU-XXX.md` con criterios de aceptación y decisiones |
| 9 | [`docs/testing/`](docs/testing/) | `analisis/` (salida de `qa-analista`) y `casos/` (salida de `disenador-casos`) |
| 10 | [`docs/setup.md`](docs/setup.md), [`tests/README.md`](tests/README.md) | Cómo levantar todo localmente y correr los tests |

**Fuente de verdad:** los archivos del repo. Las HUs están en `docs/historias/`; el issue de GitHub de cada HU solo enlaza al archivo. El tablero está en [GitHub Projects](https://github.com/users/fguzman01/projects/1). El diseño UI vive en un artifact de claude.ai ([Probo UI](https://claude.ai/artifact/Pe7F1K5x7XrggbH8wmc8fJ), privado), con una pantalla por HU.

---

## Probo (la app)

**Pitch:** herramienta de gestión de pruebas liviana para QA en equipos chicos. Genera casos desde una HU con IA, permite curarlos, ejecutarlos y verlos resumidos, con trazabilidad **HU → caso → test → resultado**.

**Flujo del MVP:** login → cargar HU con criterios → generar casos con IA → curar (aprobar o descartar) → ejecución manual → resumen.

| Épica | Qué cubre | HUs |
|---|---|---|
| E1 Acceso | Login, logout, rutas protegidas | HU-001, HU-002 |
| E2 Historias | Crear, listar, ver y editar HUs | HU-003, HU-004, HU-005 |
| E3 Generación IA | Generar casos desde una HU | HU-006 |
| E4 Curación | Aprobar o descartar casos | HU-007 |
| E5-E6 | Ejecuciones y resumen | sprint 2+ |

### Stack
| Capa | Tecnología |
|---|---|
| Front | React + Vite + TypeScript (`apps/web`) |
| API | Node + Fastify + TypeScript, JWT HS256 de 8 h (`apps/api`) |
| Base de datos | Postgres + Prisma (migraciones y seed) |
| IA | `AI_PROVIDER=fake\|groq\|claude`: `fake` en tests (determinístico), `groq` en el MVP (free tier, **sin gasto**), `claude` en la etapa producto con la key del cliente |
| Tests unitarios | En `apps/api` y `apps/web`, escritos junto con el código |
| Tests E2E | Playwright + TypeScript, playwright-bdd, Allure 3 |
| CI/CD | GitHub Actions (`ci.yml`, `deploy.yml`) |
| Hosting | Railway, entornos **dev** y **prod** con base propia cada uno |
| Reportes | Allure en [GitHub Pages](https://fguzman01.github.io/probo-qa-lab/) |

### Modelo de datos (resumen)
`User 1─* Story 1─* AcceptanceCriterion`; `Story 1─* TestCase *─* AcceptanceCriterion` (cobertura); `Story 1─* AiGeneration` (registro de cada generación, para medir a la IA). Los códigos son calculados: `HU-001` sale de `Story.number` (secuencia, puede tener huecos) y `CA1` de `AcceptanceCriterion.position`. Los casos tienen estados `PENDING → APPROVED | DISCARDED`. Detalle en [`modelo-datos.md`](docs/arquitectura/modelo-datos.md) y [`api.md`](docs/arquitectura/api.md).

---

## Sistema QA AI-First (agentes y skills)

- **Skill** = procedimiento reutilizable (pasos, plantilla, reglas de calidad) en `.claude/skills/<nombre>/SKILL.md`.
- **Agente** = rol especializado que usa skills, en `.claude/agents/<nombre>.md`.

Todos leen las mismas fuentes: HUs, arquitectura, casos existentes, historial de sprints y `tests/`. El historial es clave: un agente que sabe dónde hubo bugs prioriza mejor.

| Agente | Qué hace | Skills | Salida | Estado |
|---|---|---|---|---|
| `qa-analista` | Revisa una HU antes de desarrollarla: ambigüedades, criterios no verificables, inconsistencias con el diseño, riesgos, preguntas para el PO con respuesta sugerida | `analizar-hu` | `docs/testing/analisis/HU-XXX.md` | ✅ En uso (HU-001, HU-003) |
| `disenador-casos` | Diseña casos trazables a los criterios (particiones, valores límite, tablas de decisión, negativos), priorizados por riesgo, con Gherkin | `disenar-casos`, `escribir-gherkin` | `docs/testing/casos/HU-XXX.md` (fuente de verdad) + `HU-XXX.html` (vista con pestañas) | 🔄 PR #33 en revisión |
| `automatizador` | Convierte casos aprobados en tests spec (y BDD en las HUs elegidas) | `crear-page-object`, `crear-flow`, `crear-test-*` | `tests/` | Sprint 2 |
| `analista-resultados` | Clasifica fallas de CI y Allure (bug, flaky o ambiente) y redacta bugs | `analizar-fallas`, `reportar-bug` | issues `bug` | Sprint 3 |

Otra skill: `playwright-cli`, la herramienta por defecto para explorar el browser (snapshots, `generate-locator` para los Page Objects, requests y consola). Se corre con `npx playwright-cli` desde `tests/`.

### Flujo de una HU
```
HU escrita ─► qa-analista ─► Felipe responde dudas ─► HU Ready
   ─► disenador-casos ─► Felipe cura casos (en la PR) ─► desarrollo (Claude, PR)
   ─► deploy dev ─► automatizador ─► CI + Allure ─► OK de Felipe ─► prod + smoke
```
Cada salida de agente queda en un archivo del repo y entra por PR. Las decisiones del PO se registran en la HU (sección Notas) y en la sección "Decisiones del PO" del análisis.

---

## Pipeline (regla de oro)

Nada llega a prod sin este orden:
1. PR → checks (lint, build, unitarios)
2. Merge a `main` → deploy a **dev** (Railway)
3. Tests UI + API (spec y BDD) contra dev en GitHub Actions
4. Reporte **Allure** publicado en GitHub Pages (también cuando falla)
5. **Aprobación manual de Felipe** (environment `production`)
6. Deploy a **prod** + smoke tests (`@smoke`)

Detalle en [`pipeline.md`](docs/arquitectura/pipeline.md).

---

## Estructura del repo

```
probo-qa-lab/
├── apps/
│   ├── api/            Fastify + Prisma (src/, prisma/schema.prisma, migraciones, seed, test/)
│   └── web/            React + Vite (src/pages, src/auth, src/components)
├── tests/              Playwright
│   ├── core/           compartido: pages/ (POM), api/ (clientes), data/ (data providers), config/ (entornos)
│   ├── flows/          flujos de negocio, compartidos por spec y BDD
│   ├── spec/tests/     SUITE PRINCIPAL: ui/ y api/ (toda la regresión)
│   └── bdd/            PISTA BDD (1-2 HUs por sprint): features/ (Gherkin en español) y steps/ (llaman a flows)
├── docs/               visión, metodología, arquitectura, HUs, sprints, análisis y casos
├── .claude/
│   ├── agents/         qa-analista (+ disenador-casos en PR #33)
│   └── skills/         analizar-hu, playwright-cli (+ disenar-casos, escribir-gherkin en PR #33)
└── .github/workflows/  ci.yml, deploy.yml
```

### Decisiones de automatización
- **Patrón:** pages → flows → tests, con POM y Data Provider Model.
- **Spec es la suite principal.** BDD (playwright-bdd, mismo runner, fixtures y reporter) es una pista de aprendizaje: los steps **no tocan selectores**, solo llaman a flows.
- **Datos de prueba:** los usuarios se crean por seed en cada entorno (`qa@probo.dev` en dev, usuario de smoke en prod). Los datos de negocio los crea cada test por API y los borra al final. Ningún test depende de datos preexistentes.
- **IA en tests:** siempre `AI_PROVIDER=fake`. El header `X-Fake-AI-Scenario` fuerza escenarios de error (ver `ia.md`).
- **Seguridad:** el repo y Allure son **públicos**. Nunca deben aparecer secretos, contraseñas ni tokens en el código, los traces o los reportes.

---

## Estado actual

> Actualizado: **2026-12-16**. Verificalo con `git log --oneline -15`, `gh pr list` y `gh issue list` antes de asumirlo.

**Sprint 1** (desde 2026-10-02). Sprint 0 cerrado: repo, Railway dev/prod, pipeline completo y Allure andando.

| HU | Título | Estado |
|---|---|---|
| HU-001 | Iniciar sesión | Desarrollada (PR #28): API `/api/auth/login` y `/me`, pantalla de login, sesión con expiración. Analizada. **Faltan casos y tests E2E** |
| HU-002 | Cerrar sesión y proteger el acceso | Sin desarrollar (el guard de rutas `RequireAuth` existe; falta logout) |
| HU-003 | Crear una historia | **Ready**: análisis + decisiones del PO (PRs #30, #31). Próximo paso: diseño de casos |
| HU-004 | Listar y ver detalle | Pendiente (hoy `/historias` es un placeholder) |
| HU-005 | Editar historia | Stretch del sprint |
| HU-006 | Generar casos con IA | Pendiente; diseño en `ia.md`. La más riesgosa |
| HU-007 | Aprobar o descartar casos | Pendiente |

**Sistema QA:** `qa-analista` en uso. `disenador-casos` en **PR #33**, esperando la revisión de Felipe.

**Tests E2E:** solo hay un test dummy de health/estado (spec UI + API y un feature BDD). `docs/testing/casos/` todavía está vacío.

**Próximos pasos:**
1. Mergear PR #33 (`disenador-casos`).
2. Correr `disenador-casos` sobre HU-003. Felipe cura los casos en la PR.
3. Desarrollar HU-003 (incluye `DELETE /api/stories/:id`, necesario para limpiar datos de prueba) y HU-004.
4. Casos de HU-001 con el mismo agente, y HU-002.

**Cosas a saber:**
- El "Estado actual" de este README y el de `CLAUDE.md` se actualizan juntos, cuando cambia el foco y al cerrar cada sprint.
- Los issues de las HUs siguen abiertos aunque la HU esté desarrollada: se cierran cuando cumplen la Definition of Done (casos, tests, prod).

---

## Cómo se trabaja

- **Idioma:** español, tono casual y directo. Respuestas cortas y prácticas.
- **Paso a paso:** una cosa por vez y revisable. Si Felipe pide ir más lento, se baja el ritmo.
- **Ramas:** `feature/<issue>-descripcion`, `fix/<issue>-…`, `test/<issue>-…`, `docs/<issue>-…`.
- **Commits** en español, con el formato `tipo: descripción` (ej. `feat: generar casos desde HU`).
- **PRs:** cada una referencia su issue (`Closes #12` o `Refs #12`) y explica qué hizo y por qué. Felipe revisa y mergea.
- **Casos y tests** son lo que Felipe revisa con más detalle: claros, trazables a la HU (`CA1…CAn`) y fáciles de revisar.
- **No inventar requisitos:** lo que no está definido es una pregunta para el PO, con una respuesta sugerida.

## Levantar el proyecto

Resumen (detalle en [`docs/setup.md`](docs/setup.md)):

```bash
docker compose up -d                       # Postgres local (puerto 5433)
cd apps/api && npm ci && npm run db:migrate && npm run db:seed && npm run dev   # API en :4100
cd apps/web && npm ci && npm run dev       # Web en :5173
cd tests && npm ci && TEST_ENV=local npm test   # Playwright (spec + BDD)
```

| Entorno | Web | API |
|---|---|---|
| dev | https://web-dev-467e.up.railway.app | https://api-dev-12f8.up.railway.app |
| prod | https://web-production-1e8d7.up.railway.app | https://api-production-82b3.up.railway.app |
