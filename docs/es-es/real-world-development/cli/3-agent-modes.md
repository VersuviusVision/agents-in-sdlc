---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para construir el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya hemos añadido una funcionalidad pequeña al proyecto. Los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI está diseñado para integrarse en el flujo existente de una organización y garantizar que construimos lo correcto de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo dirigido por agentes: partirás de una incidencia para crear una nueva funcionalidad, comprobarás que el código sea válido, validarás su comportamiento y, finalmente, la combinarás con el proyecto.

> [!NOTE]
> Continuarás con la misma conversación y rama a lo largo del flujo de la funcionalidad. Normalmente utilizarías ramas o PR distintas para tipos de archivos diferentes, pero aquí seguiremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación de Copilot desde una incidencia de GitHub.
- definirás los requisitos en modo **Plan**.
- implementarás la nueva funcionalidad con el modo **Autopilot**.
- revisarás el código.
- validarás manualmente la funcionalidad en un navegador reenviado.

Durante el resto de esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación mediante MCP, crearás un agente QA y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del trabajo pendiente describe la funcionalidad, pero aspectos como la combinación de categorías requieren acuerdo antes de desarrollar. Utilizarás el modo **Plan** para resolver esas decisiones y después autorizarás una implementación acotada con **Autopilot**.

## Flujo de trabajo

La introducción de agentes de programación con IA no cambia los fundamentos:

1. Empieza por una incidencia registrada que describa el trabajo.
2. Crea un plan de lo que hay que desarrollar.
3. Desarrolla y revisa el código.
4. Ejecuta las pruebas para validar el código.
5. Valida manualmente la nueva funcionalidad.
6. Crea una solicitud de incorporación de cambios (PR).
7. Cuando el código se haya revisado y la integración continua haya finalizado correctamente, combina el código.

> [!NOTE]
> Los detalles exactos varían según el equipo y la organización, pero la mayoría siguen esta misma secuencia.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive:** tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan:** el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot:** el agente trabaja de forma autónoma, escribe código, ejecuta pruebas y itera hasta completar la tarea.

Empieza en modo **Plan**, revisa el plan y utiliza **Autopilot** para implementarlo.

## Empezar desde la incidencia

Antes de iniciar el trabajo de filtrado, vuelve a tu codespace y confirma que el repositorio y el terminal están preparados.

1. Vuelve a tu codespace. Si está detenido, reinícialo.
2. Confirma que la PR de valoraciones por estrellas está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las flechas para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

Observa que la indicación comienza por `#7` o un número similar. El prefijo `#` permite incorporar una incidencia o solicitud de incorporación de cambios de GitHub al contexto.

## Planificar la funcionalidad de filtrado

Planificar te permite definir el enfoque antes de pasar el trabajo a Copilot.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para pasar a modo **Plan**. Confirma que el indicador situado debajo de la indicación muestra **Plan**.
2. Después de la referencia a la incidencia añadida antes, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot podrá hacer preguntas sobre el comportamiento del filtrado. Respóndelas según tus preferencias.
4. Cuando el plan esté listo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Revisa el plan y pide a Copilot que modifique las partes que no coincidan con tus decisiones.

## Aprobar Autopilot

Con el plan revisado, es el momento de implementarlo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión instalada.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera código y ejecuta las pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación inmediatamente, así que revisa primero el plan. Si Copilot indica dependencias ausentes o conflictos de puerto, resuelve el problema antes de dar por superadas las comprobaciones.

## Revisar y comprobar la implementación

El código generado debe revisarse antes de combinarse.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en modo **Interactive**.
2. Introduce `/diff` e inspecciona la implementación y las pruebas del filtrado.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones y pide a Copilot que resuelva los fallos.

## Explorar la nueva funcionalidad

Comprueba que la funcionalidad funciona en el navegador.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, por editorial y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el estado sin resultados coinciden con la incidencia y las decisiones.
5. Vuelve al codespace y pide a Copilot que detenga el servidor de desarrollo.

## Resumen y pasos siguientes

Has utilizado diferentes modos de conversación para desarrollar y revisar una funcionalidad.

- has iniciado una conversación desde una incidencia de GitHub;
- has definido requisitos en modo **Plan**;
- has implementado la funcionalidad con **Autopilot**;
- has revisado el código;
- has validado la funcionalidad manualmente en un navegador reenviado.

Ahora profundizaremos en la generación de código y las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
