---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

Has utilizado GitHub Copilot para añadir documentación, crear una sección de juegos relacionados y aplicar mejoras de accesibilidad. Ahora revisarás los cambios y, si hace falta, proporcionarás comentarios.

> [!NOTE]
> Los fundamentos de diseño de software y DevOps siguen siendo los mismos con IA generativa. Debes revisar siempre el código y seguir el proceso habitual.

## Seguridad y el agente en la nube

El agente en la nube trabaja de forma asincrónica y puede tener estas restricciones:

- Solo lectura sobre el repositorio y escritura limitada a la rama de trabajo.
- Ejecución en GitHub Actions dentro de un entorno efímero.
- Los flujos de GitHub Actions requieren aprobación humana.
- El acceso a recursos externos está limitado por defecto.

## Revisar la documentación generada

1. Abre el repositorio en github.com.
2. Selecciona **Pull Requests** y abre la PR titulada **Add missing documentation** o una similar.
3. Selecciona **Files changed** y revisa los comentarios TSDoc y las cabeceras de archivo.
4. Vuelve a **Conversation** y aprueba los flujos si están pendientes.
5. Comprueba que las validaciones de la aplicación Astro finalicen correctamente.

> [!NOTE]
> Puede aparecer una advertencia indicando que Copilot está bloqueado por el cortafuegos. Es el comportamiento esperado si el acceso externo está limitado.

## Solicitar cambios

Puedes etiquetar a Copilot en comentarios de la solicitud o en líneas concretas del código:

```plaintext
@copilot, please add TSDoc comments to the exported TypeScript functions and a file-header comment to each changed file.
```

Ejemplos de cambios posibles:

- añadir cabeceras descriptivas a los archivos;
- añadir comentarios TSDoc a archivos TypeScript y Astro;
- crear un README que describa la estructura de la aplicación.

Cuando Copilot termine, revisa el nuevo commit en **Files changed**. Puedes iterar hasta que estés conforme y después convertir la PR de borrador a lista para revisión y combinarla.

## Revisar los juegos relacionados

1. Abre la PR titulada **Show related games on the game details page** o una similar.
2. Revisa los archivos modificados y confirma el comportamiento.
3. Comprueba que los flujos pendientes se ejecutan.
4. Opcionalmente, cambia a la rama creada por Copilot en tu codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Pide cambios mediante comentarios si necesitas ajustar el número de juegos relacionados o añadir documentación.

## Revisar las funciones de accesibilidad

Revisa la PR del modo de alto contraste y el modo claro solicitado.

Presta atención a:

- los controles de cambio entre modos;
- el almacenamiento local de preferencias;
- los cambios de CSS;
- atributos de accesibilidad, como etiquetas ARIA y navegación con teclado;
- el código JavaScript o TypeScript que gestiona el modo.

Cuando hayas revisado la PR, aprueba los flujos pendientes si hace falta y prueba los modos en el navegador.

## Ejercicio opcional: seguir delegando

Asigna nuevas incidencias de trabajo al agente en la nube:

- crear un formulario de interés de patrocinador;
- implementar paginación;
- añadir validación y gestión de errores.

## Resumen

Has completado el recorrido del agente en la nube:

- has inspeccionado los archivos de instrucciones;
- has asignado incidencias y supervisado su ejecución asincrónica;
- has creado y utilizado un agente de accesibilidad;
- has supervisado y orientado sesiones desde el panel de agentes;
- has revisado solicitudes y solicitado cambios mediante comentarios.

## Revisar y continuar

Puedes seguir explorando los otros recorridos:

- **[Recorrido de VS Code](../../vscode/)**: modo agente y MCP desde el IDE.
- **[Recorrido de la CLI](../../cli/)**: dos cambios revisados con Plan, Autopilot, habilidades, QA, Playwright MCP y Agent Merge.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Procedimientos recomendados del entorno del agente en la nube][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente en la nube][agent-firewall]

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
