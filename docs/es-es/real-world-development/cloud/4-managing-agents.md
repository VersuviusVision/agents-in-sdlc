---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El agente en la nube funciona de forma asincrónica y autónoma, pero conviene supervisar sus tareas. El [panel de agentes][agents-page] de GitHub.com permite ver todas las tareas con solicitudes de incorporación de cambios abiertas, inspeccionar las operaciones realizadas y orientar una sesión en curso.

En esta lección:

- explorarás el panel de agentes para supervisar tareas.
- orientarás una sesión activa para solicitar funcionalidad adicional.

## Escenario

Después de asignar el modo de alto contraste, el equipo considera útil añadir también un modo claro. Como Copilot ya está trabajando en los estilos y el control de alternancia, quieres indicarle que incluya ambos modos.

## Revisar las tareas del agente

1. Abre el [panel de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas principales y laterales. Deberías ver:
   - actualización de documentación;
   - generación de API para modificar juegos;
   - incorporación del modo de alto contraste.
3. Selecciona una tarea activa y revisa sus operaciones.

> [!NOTE]
> Los pasos exactos dependen del estado del trabajo y del enfoque utilizado por Copilot.

El panel derecho muestra la solicitud de incorporación de cambios y los archivos modificados.

## Orientar al agente

1. Selecciona la sesión de alto contraste.

   ![Sesión de accesibilidad en el panel de control](../../../_images/ex6-accessibility-session.png)

2. Espera a que finalice la configuración y observe cómo empieza el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, introduce:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarea del agente en la nube con el diálogo de orientación](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Copilot reconocerá la solicitud y la incorporará a su flujo.

## Resumen y pasos siguientes

Has utilizado el panel de agentes como centro de control para supervisar y orientar sesiones del agente en la nube.

Después, [iterarás sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Panel de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
