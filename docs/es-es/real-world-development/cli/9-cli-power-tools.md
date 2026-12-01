---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora los comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de CLI, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con ella. Estos comandos exponen funciones avanzadas, información interna y opciones de configuración adicionales. Ya has utilizado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora exploraremos otros útiles.

En esta lección:

- utilizarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto de la conversación.
- utilizarás `/model` para consultar los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás comandos opcionales para trabajar en paralelo, crear worktrees y delegar en el agente en la nube.

## Escenario

Ya has completado el flujo principal de la CLI. Ahora veremos algunas funciones adicionales: gestionar el contexto, cambiar de modelo, compartir sesiones y delegar opcionalmente el trabajo al [agente GitHub Copilot en la nube][about-cloud-agent].

## Explorar el contexto de Copilot CLI

Cuando trabajes en tareas grandes o complejas, es posible que alcances el límite de contexto máximo del modelo. Copilot CLI compacta automáticamente la conversación cuando hace falta y puedes inspeccionar o compactarla tú mismo con comandos de barra.

1. Vuelve a tu codespace e inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se distribuye el contexto entre las instrucciones del sistema, las herramientas, los mensajes y el espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede que no haya cambios drásticos si la conversación ya es breve.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Utiliza `/compact` cuando quieras elegir el momento. Utiliza `/clear` o `/new` al cambiar a una tarea distinta para empezar una conversación nueva.

## Elegir el modelo

Los distintos modelos tienen diferentes puntos fuertes y cada desarrollador tiene sus preferencias. Copilot CLI permite consultar y seleccionar el modelo que quieres utilizar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Compartir una sesión

Trabajar en equipo y compartir lo aprendido ayuda a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` en la versión que tengas instalada.
2. Si quieres compartir esta sesión, elige el destino que mejor se ajuste a tus necesidades, por ejemplo `/share file` para exportarla localmente a Markdown.
3. Revisa el contenido exportado antes de enviarlo a otras personas o publicarlo. Las exportaciones de sesiones pueden incluir indicaciones, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio ni de la conversación que tu equipo no haya previsto compartir.

## Opcional: ampliar el trabajo o delegarlo

El taller principal ya está completo. Copilot CLI también ofrece comandos para tareas más grandes:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea al agente GitHub Copilot en la nube, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear worktrees adicionales o trabajo remoto. Empieza una tarea nueva y bien delimitada antes de probarlos y revisa el resultado mediante el flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y pasos siguientes

Los comandos de barra de Copilot CLI te permiten configurarla, compartir sesiones y consultar lo que ocurre internamente. En esta lección:

- has utilizado `/context` y `/compact` para ver cómo Copilot gestiona el contexto de la conversación.
- has utilizado `/model` para consultar los modelos disponibles.
- has aprendido cómo `/share` puede exportar o compartir una sesión.
- has explorado comandos opcionales para trabajar en paralelo, crear worktrees y delegar en el agente en la nube.

Hay más comandos de barra disponibles y aún puedes seguir explorando Copilot CLI. Cerremos el recorrido [revisando lo aprendido][next-lesson] y otras formas de seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente GitHub Copilot en la nube][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
