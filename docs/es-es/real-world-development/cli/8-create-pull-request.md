---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil QA y las pruebas, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Ya combinaste tú mismo la PR de valoraciones por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la habilidad y el agente QA en varias PR. Para agilizar el taller, todo el flujo de filtrado y calidad permanece en una conversación y una rama, y todo ese trabajo se incorpora a esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación.
- inspeccionarás el cambio completo y las pruebas de verificación.
- crearás la PR del filtrado.
- habilitarás Agent Merge solo después de la revisión y confirmarás que se ha combinado la PR.

## Escenario

Durante el flujo de filtrado has utilizado Copilot para planificar, implementar y comprobar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante de la PR sin que el desarrollador pierda el control de la autorización.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Al habilitarlo, Copilot resuelve los bloqueos de la PR: corrige comprobaciones de integración continua (CI) que fallen, responde a comentarios de revisión y realiza un rebase cuando haga falta. Después habilita la combinación automática de GitHub si la configuración del repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** personalmente. Agent Merge puede asumir esa responsabilidad una vez que hayas revisado el trabajo y hayas decidido que está listo.

## Utilizar Agent Merge para gestionar la PR

1. Vuelve a tu codespace.
2. Abre el diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una PR mediante `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua. Cuando todo finalice correctamente, realizará la combinación.
7. Comprueba que aparece un mensaje similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no elude aprobaciones obligatorias, protección de ramas, colas de combinación, ajustes del repositorio ni permisos ausentes. Si se bloquea, lee el motivo indicado y realiza la combinación revisada manualmente si tu repositorio lo permite.

## Resumen y pasos siguientes

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora el proceso de solicitudes de incorporación de cambios.

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de combinación;
- has inspeccionado el cambio completo y las pruebas de verificación;
- has creado la PR de filtrado;
- has habilitado Agent Merge solo después de la revisión y confirmado su combinación.

Después, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
