---
title: "Ejercicio 2 - Agente GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Muchas organizaciones tienen deuda técnica: problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funcionalidades que llevan mucho tiempo en el trabajo pendiente. El agente GitHub Copilot en la nube puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios en borrador para que una persona la revise.

Explorarás:

- cómo personalizar el entorno de generación de código;
- cómo garantizar operaciones seguras;
- la importancia de delimitar bien las incidencias;
- cómo asignar incidencias a Copilot.

## Escenario

Tailspin Toys quiere reducir deuda técnica. Además, el equipo de diseño quiere mostrar juegos relacionados en cada página de detalles para facilitar la exploración.

## Introducción al agente en la nube

El [agente GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano como lo haría una persona desarrolladora. Puedes asignarle una incidencia de GitHub; después crea una solicitud de incorporación de cambios en borrador, prepara un entorno y empieza a trabajar. Puedes revisar su sesión mientras progresa o cuando termine.

## Importancia de las instrucciones bien acotadas

Copilot no elimina la necesidad de definir con claridad el trabajo. Incluso una operación sencilla puede tener complejidad. Consulta las [prácticas recomendadas para agentes en la nube][cloud-agent-best-practices] y delimita las tareas por etapas.

## Instrucciones personalizadas

Lee los archivos de instrucciones antes de asignar trabajo:

- `.github/copilot-instructions.md`: revisa las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`.

Al asignar la incidencia **Code lacks documentation**, observa los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de archivo generadas.

## Preparar el entorno

El agente en la nube utiliza GitHub Actions. El flujo `.github/workflows/copilot-setup-steps.yml` prepara Node.js, las dependencias, los navegadores de Playwright y la base de datos SQLite.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run db:setup
```

El flujo tiene un único trabajo, `copilot-setup-steps`, que se ejecuta antes de que Copilot empiece.

## Añadir documentación

1. Abre el repositorio en github.com.
2. Selecciona **Issues** y **New issue**.
3. Crea una incidencia en blanco titulada `Code lacks documentation`.
4. Como descripción:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. Selecciona **Create** y después **Assign to Copilot**.
6. Selecciona **Assign**.
7. Abre la PR creada y sigue su sesión.

## Añadir una sección de juegos relacionados

1. Crea una incidencia titulada `Show related games on the game details page`.
2. Utiliza esta descripción:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Crea la incidencia y selecciona **Assign to Copilot**.

No hace falta supervisar continuamente al agente: puedes volver cuando termine y revisar el resultado.

## Resumen y pasos siguientes

Has aprendido a asignar incidencias al agente en la nube y a supervisar su entorno, planificación y ejecución.

Después, [crearás y utilizarás agentes personalizados][next-lesson].

## Recursos

- [Acerca del agente GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Procedimientos recomendados del entorno del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
