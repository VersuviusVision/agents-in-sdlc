---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o dominios concretos. Se definen en `.github/agents` y pueden incorporar instrucciones, prácticas recomendadas y conocimientos del dominio.

Cada perfil tiene frontmatter YAML con `name` y `description` y un texto Markdown que define el comportamiento del agente.

Un agente personalizado es el trabajador; las habilidades son las herramientas que puede utilizar.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para adaptarlo a tu entorno.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- utilizarás el agente en Copilot Chat para implementar un modo de alto contraste.

## Escenario

Tailspin Toys quiere que su plataforma sea accesible. El equipo de diseño ha solicitado un modo de alto contraste que pueda activarse y desactivarse y que conserve la preferencia.

## Revisar el agente de accesibilidad

1. Crea una rama nueva desde `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Revisa el frontmatter YAML y los campos `name` y `description`.

> [!CAUTION]
> `name` y `description` son obligatorios.

4. Revisa las responsabilidades principales, las prácticas de accesibilidad, los ejemplos y los errores habituales.

## Utilizar el agente en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en el selector de agentes de Copilot Chat.

1. Selecciona **Agent** en el selector si no está activo.

   ![Selector de agentes en Copilot Chat](../../../_images/shared-chat-mode-selector.png)

2. Abre el selector situado bajo el cuadro de indicaciones y selecciona **Accessibility agent**.
3. Envía:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el proyecto, propondrá cambios y los aplicará. Revisa las diferencias y utiliza **Keep** o **Undo**.

## Resumen y pasos siguientes

Has utilizado un agente personalizado especializado en accesibilidad. A continuación, [supervisarás y orientarás su trabajo][next-lesson].

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
