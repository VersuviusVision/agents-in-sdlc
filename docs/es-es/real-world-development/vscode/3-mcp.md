---
title: "Ejercicio 3 - Comprobar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Ya has construido la funcionalidad de filtrado. Ahora conectarás el servidor MCP de Playwright y permitirás que Copilot controle un navegador real para comprobarla antes de abrir una solicitud de incorporación de cambios.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP);
- añadirás el servidor MCP de Playwright;
- pedirás a Copilot que pruebe el filtrado en el navegador;
- publicarás la rama y abrirás una PR.

## Qué es MCP

Model Context Protocol (MCP) permite a los agentes comunicarse con herramientas y servicios externos.

![Diagrama del modo agente y su interacción con el contexto, el modelo y las herramientas MCP](../../../_images/ex1-mcp-diagram.png)

Los servidores MCP actúan como puentes con herramientas externas. Por ejemplo:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: gestiona repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: automatiza acciones en el navegador.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica la editorial y considera las implicaciones de seguridad.

## Revisar la configuración MCP

Abre `.vscode/mcp.json`. Deberías ver el servidor remoto `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

## Añadir Playwright MCP

Añade una entrada `playwright` junto a `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. `playwright` es local: VS Code lo inicia mediante `npx`. El marcador `--headless` ejecuta el navegador sin interfaz visible.

## Iniciar y autorizar el servidor

1. En `.vscode/mcp.json`, selecciona **Start** encima de la entrada `playwright`.
2. Si VS Code pide confirmación de confianza, revisa la configuración y autorízala.

## Probar el filtrado

Con el servidor conectado y la aplicación activa, pide a Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Lee el informe frente a los criterios de aceptación. Si algo falla, pide a Copilot que corrija el código antes de crear la PR.

## Publicar la rama y crear la PR

1. Abre **Source Control** y revisa los cambios.
2. Prepara los cambios y genera un mensaje de confirmación.
3. Selecciona **Publish** para enviar la rama.
4. En Copilot Chat, pide a Copilot que encuentre la incidencia relacionada y cree la PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

Revisa el enlace generado, pero no combines todavía la PR.

## Resumen y pasos siguientes

Has aprendido a utilizar MCP, añadir Playwright MCP, probar la funcionalidad en un navegador y publicar la rama.

A continuación, [crearás un agente personalizado][next-lesson] para agilizar tareas centradas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
