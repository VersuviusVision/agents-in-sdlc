---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo agente, Copilot trabaja de forma autónoma: explora el proyecto, propone cambios, edita archivos y ejecuta comandos. Copilot Chat muestra cada llamada de herramienta y cada edición. Puedes revisar las diferencias y orientar el proceso mediante nuevas indicaciones.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad;
- revisarás y aceptarás las modificaciones propuestas;
- orientarás la sesión para añadir un modo claro junto al de alto contraste.

## Supervisar el progreso

1. Vuelve a la vista de Copilot Chat.
2. Observa las lecturas, modificaciones y comandos ejecutados.
3. Cuando aparezca una diferencia, selecciona **Keep** para aceptar el cambio o **Undo** para revertirlo.
4. Abre **Files changed** para ver el conjunto completo de archivos modificados.

> [!NOTE]
> Si una herramienta solicita permiso, por ejemplo para ejecutar un terminal, revisa el comando y selecciona **Allow** solo si procede.

## Añadir el modo claro

Cuando esté implementado el modo de alto contraste, envía esta indicación:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

El agente continuará la misma conversación y podrá utilizar el contexto anterior. Revisa cada diferencia con **Keep** o **Undo**.

Si el agente propone una dirección incorrecta, utiliza el botón **Stop** y envía una indicación aclaratoria.

## Revisar el conjunto de cambios

1. Abre la vista **Source Control**.
2. Revisa los archivos modificados.
3. Comprueba los componentes Astro, los estilos, las pruebas y los patrones de accesibilidad: atributos ARIA, navegación con teclado, HTML semántico y almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios.

## Resumen y pasos siguientes

Has supervisado y orientado una sesión de agente mientras se ejecutaba.

En esta lección:

- has supervisado el trabajo en tiempo real;
- has aceptado o rechazado modificaciones concretas;
- has dirigido la sesión mediante nuevas indicaciones.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo agente][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
