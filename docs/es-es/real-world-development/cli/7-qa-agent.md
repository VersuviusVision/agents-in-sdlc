---
title: "Lección 7 - Crear y utilizar un agente QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar el filtrado en un navegador. Ahora reunirás esas funciones en un agente personalizado con un proceso de QA claramente definido.

En esta lección:

- explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP.
- crearás e inspeccionarás un perfil reutilizable de control de calidad.
- seleccionarás el agente QA y revisarás sus conclusiones frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere revisar de forma coherente los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento del navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar ese proceso y proporcionar un informe reutilizable.

## Qué es un agente personalizado

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe su finalidad, instrucciones y herramientas disponibles. En este taller definirás una función QA en `.github/agents/qa.agent.md` y la seleccionarás en Copilot CLI.

Las personalizaciones cumplen funciones diferentes: las instrucciones del repositorio describen los estándares del equipo; la habilidad `quality-checks` agrupa comprobaciones repetibles; Playwright MCP proporciona herramientas del navegador; y el perfil QA indica a Copilot cómo utilizar esas funciones para evaluar los requisitos e informar de los resultados.

## Crear el perfil QA

Antes de abrir la PR de la funcionalidad, pedirás a Copilot que cree un perfil QA reutilizable.

1. Vuelve a tu codespace y confirma que la conversación de filtrado está en modo **Interactive**.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspeccionar el perfil

Antes de utilizar el nuevo agente, revisa su perfil para confirmar que Copilot ha capturado el flujo y los límites previstos.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. `description` es obligatorio; `name` es opcional, aunque ayuda a mostrar un nombre claro.
3. Confirma que QA parte de los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que QA aporta pruebas, pide permiso antes de modificar código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si falta alguna responsabilidad o límite, pide al agente predeterminado que revise el perfil.

## Ejecutar QA frente a la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y selecciona QA.

1. Activa el agente:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Es posible que el agente no aparezca inmediatamente en la lista. El comando anterior lo activará.

2. Pide al agente QA que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe cuando QA termine.

## Resumen y pasos siguientes

Has añadido una función especializada reutilizable al flujo de trabajo.

- has explorado cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- has creado e inspeccionado un perfil reutilizable de QA;
- has seleccionado el agente QA y revisado sus conclusiones frente a la incidencia.

Ya tienes preparada la implementación, la actualización de la habilidad, el perfil QA, las pruebas y el informe de verificación. Después, [los reunirás en una PR de funcionalidad y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
