---
title: "Ejercicio 2 - Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones de una aplicación suelen afectar a varios archivos y requieren ejecutar pruebas. El modo agente de Copilot puede explorar el proyecto, actualizar los archivos necesarios, ejecutar pruebas y corregir errores.

En este ejercicio:

- Copilot Agent Mode explorará el proyecto e identificará los archivos relevantes.
- implementará una funcionalidad en la interfaz y la capa de datos.
- revisarás el código y las pruebas antes de combinarlo.

## Escenario

A medida que crece la lista de juegos, necesitas permitir el filtrado por categoría y editorial. Ya has creado el ayudante de editoriales en el ejercicio anterior.

## Ejecutar el sitio

1. Vuelve a tu codespace y confirma que estás en `main`.
2. Crea una rama:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el servidor:

   ```bash
   npm run dev
   ```

4. Abre `http://localhost:4321` o el túnel correspondiente.

Tailspin Toys es una aplicación Astro que consulta una base de datos SQLite mediante Drizzle. Los ayudantes reutilizables viven en `src/lib/` y la interactividad se añade con scripts Astro.

## Revisar el trabajo pendiente

1. Abre Copilot Chat, selecciona **New Chat** y después **Agent**.
2. Pide a Copilot que revise las incidencias:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

3. Revisa la lista priorizada.

## Revisar las instrucciones

Abre `.github/instructions/ui.instructions.md` y revisa la arquitectura, el diseño de componentes, la accesibilidad y las instrucciones específicas de Astro, Tailwind y Drizzle.

## Implementar el filtrado

1. Selecciona **Add Context**, después **Instructions** y la instrucción **ui**.
2. Confirma que **Agent** está seleccionado.
3. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Copilot explorará el proyecto, localizará las funciones de datos y la interfaz, modificará los archivos y ejecutará las pruebas.
5. Selecciona **Continue** cuando se soliciten permisos.
6. Si una prueba falla, permite que Copilot investigue y corrija el problema.
7. Revisa el código generado y las pruebas.
8. Prueba el filtrado en el navegador y selecciona **Keep** para aceptar los cambios correctos.

> [!CAUTION]
> Siempre debes revisar el código generado por Copilot o cualquier herramienta de IA.

## Resumen y pasos siguientes

Has utilizado el modo agente para implementar una funcionalidad a través de la interfaz y la capa de datos.

Ahora [comprobarás la funcionalidad con Playwright MCP][next-lesson].

## Recursos

- [Modos Ask, Edit y Agent de Copilot][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
