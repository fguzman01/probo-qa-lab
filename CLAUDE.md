# Probo — Contexto para Claude

## Objetivo del proyecto
Construir un **sistema de testing AI-First**: un conjunto de **skills y agentes de Claude Code** que apoyan de punta a punta las labores de un QA Engineer. Todas estas herramientas deben poder leer:
- Historias de usuario (HU)
- Diseños del sistema (arquitectura, flujos, modelos de datos)
- Historial de testing de sprints anteriores (casos, resultados, bugs)

…para generar los casos de prueba más robustos posibles y apoyar la automatización, ejecución y análisis de resultados.

Para tener un proyecto real sobre el cual trabajar, se desarrolla desde cero **Probo**, una app de gestión de pruebas con IA, que es a la vez el **sistema bajo prueba** y un **producto** con potencial de monetizar.

Detalles: `docs/vision.md`, `docs/metodologia.md`, `docs/sistema-qa-ai.md`, `docs/arquitectura/pipeline.md`.

## Roles
Felipe es el **PO y QA Automation Engineer senior** (~13 años, fuerte en Playwright y TypeScript). Usa este repo para dominar el flujo completo de **QA con apoyo de IA sobre Playwright**, incluido un pipeline en Azure DevOps.

**Modelo mixto** (desde 2026-12-16; reemplaza el "Claude produce todo"):

| Quién | Qué |
|---|---|
| **Claude y los agentes** generan el primer borrador | Código de la app (front, API, tests unitarios), análisis de HUs, casos de prueba, **fixtures**, flows, data providers y tests Playwright (spec y BDD), análisis de fallas y reportes de bugs. Los fixtures se entregan explicados (qué preparan, qué limpian y por qué), porque Felipe los revisa con especial detalle |
| **Felipe escribe a mano** las partes finas | **Estructura de los Page Objects** y **pipelines** (GitHub Actions / Azure). Claude **guía y revisa**, pero **no entrega ese código hecho** |
| **Felipe decide y revisa** | Prioriza, responde dudas de las HUs, cura casos, revisa y corrige tests y PRs, aprueba el paso a prod |

## Cómo colaboramos
- Idioma: **español**, tono casual y directo. Respuestas **cortas y prácticas**, sin sobre-explicar.
- **Explicar el porqué antes de implementar algo nuevo**, en lenguaje simple.
- **Ir paso a paso** y esperar el OK de Felipe antes de cada paso. Si pide ir más lento, bajar el ritmo. **No poner estimaciones de tiempo.**
- **Si algo no se sabe, decirlo directo**, sin adivinar.
- En las partes que escribe Felipe (Page Objects, pipelines): explicar el concepto, dar pistas o esqueletos mínimos si los pide, y **revisar su código** señalando problemas y por qué. No escribir la solución completa.
- **Al entregar o revisar un test**, señalar sus riesgos para que Felipe aprenda a detectarlos: selectores frágiles, esperas fijas (`waitForTimeout`), aserciones débiles o ausentes, dependencia de datos o de orden, falta de limpieza.
- Lo que genera Claude se entrega vía **PR** con una explicación breve de qué hizo y por qué. Casos y tests: claros, trazables a la HU y fáciles de revisar.
- **Una tarea por rama y PR.**

## Principio AI-First
**La IA propone, el QA decide.** La IA genera los borradores; Felipe revisa, corrige con criterio y escribe a mano las partes finas. Nada se da por terminado sin validación humana. Lo que la IA generó y lo que Felipe corrigió se registra en "Uso de agentes" de cada `sprint-XX.md`.

## Automatización
- **Playwright + TypeScript**, patrón **POM** y **Data Provider Model**.
- **Suite principal (spec):** pages → flows → tests. Cubre toda la regresión de UI y API.
- **Pista BDD (aprendizaje):** Gherkin en español con **playwright-bdd** (mismo runner, fixtures y reporter que spec) para **1-2 HUs por sprint**. Los steps **reutilizan los flows** de la suite principal; solo se agregan features y steps encima.
- Ambas comparten `tests/core/` (pages, clientes API, data providers) y `tests/flows/`.
- Cobertura de **front (UI)** y **API**.
- Reportes con **Allure**.
- **Exploración del browser:** `playwright-cli` por defecto (skill `.claude/skills/playwright-cli`, `npx playwright-cli` desde `tests/`): snapshots, `generate-locator` para los Page Objects, `requests`/`console`/`route` para explorar. El MCP de Playwright solo si la CLI no alcanza.
- **Page Objects** en `tests/core/pages/` (compartidos por spec y BDD); clientes de API en `tests/core/api/`.
- **Datos de prueba:** usuarios de login precreados por seed en cada entorno; los datos de negocio los crea cada test por API al inicio y los elimina al final (fixtures de Playwright).
- **IA en tests:** la API tiene `AI_PROVIDER=fake|groq|claude`. En tests se usa `fake` (respuestas fijas y predecibles); el MVP usa `groq` (free tier, sin gasto); `claude` queda para la etapa producto con la key del cliente.

## Regla de oro del pipeline
Ningún desarrollo llega a prod sin este orden:
1. Deploy a **dev** (Railway)
2. Tests UI + API contra dev vía **GitHub Actions**
3. Reporte **Allure publicado en GitHub Pages**
4. OK de Felipe (aprobación manual)
5. Recién ahí, deploy a **prod** + smoke test

Detalle en `docs/arquitectura/pipeline.md`.

## Stack
- Repo: **monorepo** (`apps/web`, `apps/api`, `tests/`, `docs/`, `.claude/`), **público**
- Front: React + Vite + TypeScript
- API: Node + Fastify + TypeScript, login con JWT
- Base de datos: Postgres + Prisma (migraciones y seed)
- Tests unitarios: los escribe Claude junto con el código de la app
- Tests: Playwright + TypeScript, playwright-bdd, Allure 3
- CI/CD: GitHub Actions
- Hosting: Railway (entornos **dev** y **prod**)
- Reportes: GitHub Pages
- Tablero: GitHub Projects ([Probo](https://github.com/users/fguzman01/projects/1))

## Estado actual
> Actualizado: 2026-12-16. Verificar con `git log`, `gh pr list` y `gh issue list` antes de asumirlo.

- **Sprint:** 1 (desde 2026-10-02) · Sprint 0 cerrado
- **Hecho:** Prisma + migraciones + seed · HU-001 desarrollada (login, `/me`, sesión con expiración; faltan casos y tests E2E) · HU-003 **Ready** (análisis + decisiones del PO) · agente `qa-analista` en uso
- **En revisión:** PR #33, agente `disenador-casos` (skills `disenar-casos`, `escribir-gherkin` + vista HTML de casos)
- **Plan acordado (paso a paso, OK de Felipe en cada uno):**
  1. Modelo mixto en este archivo
  2. Casos: revisar/mergear #33 → `disenador-casos` sobre HU-001 (antes, Felipe confirma sus decisiones de PO) y HU-003 → Felipe cura
  3. Desarrollar HU-003 (API + formulario + `DELETE /api/stories/:id`), Claude escribe y Felipe revisa
  4. Automatizar HU-001 y HU-003 (spec + BDD en HU-003): Felipe escribe la estructura de los Page Objects; Claude genera fixtures, flows, data providers y tests, y señala sus riesgos; Felipe revisa
  5. "Uso de agentes" en `sprint-01.md` · Bonus: `azure-pipelines.yml` escrito por Felipe con guía de Claude
- **Pendiente aparte:** HU-004, HU-002 (falta el logout), HU-006, HU-007
- Detalle por HU en `README.md` (Estado actual) y `docs/sprints/sprint-01.md`

> Actualizar esta sección cuando cambie el foco y al cerrar cada sprint (junto con el "Estado actual" del `README.md`).

## Dónde está cada cosa
- Mapa del proyecto (para orientarse rápido): `README.md`
- HUs: `docs/historias/HU-XXX.md` (el issue del tablero enlaza al archivo)
- Análisis de HUs (`qa-analista`): `docs/testing/analisis/HU-XXX.md`, con la sección "Decisiones del PO"
- Diseños del sistema: `docs/arquitectura/` (`modelo-datos.md`, `api.md`, `ia.md`, `pipeline.md`)
- Diseño UI: [Probo UI](https://claude.ai/artifact/Pe7F1K5x7XrggbH8wmc8fJ) (artifact de diseño; cada HU enlaza su pantalla)
- Casos de prueba (`disenador-casos`): `docs/testing/casos/HU-XXX.md` (fuente de verdad) + `HU-XXX.html` (vista generada)
- Historial de testing: `docs/sprints/sprint-XX.md` (resultados, bugs, retro)
- Skills: `.claude/skills/<nombre>/SKILL.md`
- Agentes: `.claude/agents/<nombre>.md`

## Convenciones
- Ramas: `feature/<issue>-descripcion`, `fix/<issue>-descripcion`, `test/<issue>-descripcion`, `docs/<issue>-descripcion`
- Commits en español: `tipo: descripción` (ej. `feat: generar casos desde HU`)
- Todo PR referencia su issue: `Closes #12` si lo completa, `Refs #12` si es un paso intermedio (ej. el análisis de una HU).
