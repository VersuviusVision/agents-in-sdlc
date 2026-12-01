---
title: "Lección 2 - Añadir valoraciones por estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has instalado Copilot CLI y probado una conversación. Ahora puedes realizar el primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación específica de Copilot en una rama de funcionalidad.
- pedirás al agente que realice un cambio pequeño en el proyecto.
- revisarás el cambio con `/diff`.
- ejecutarás la aplicación y confirmarás el cambio en un navegador reenviado.
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas que ya aparece en su página de detalles. Las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como preparación, pedirás al agente que muestre la valoración existente en cada tarjeta.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. Una conversación normal utiliza el repositorio y la rama de Git que estén activos en el terminal. Las conversaciones guardadas permiten volver al mismo trabajo, mientras que los archivos y la rama siguen siendo el estado habitual de Git en el disco.

Dentro de una conversación verás las indicaciones y respuestas, la actividad de herramientas y los cambios que puedes inspeccionar con `/diff`.

## Iniciar una conversación y solicitar el cambio

1. Vuelve a tu codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot:

   ```bash
   copilot --yolo
   ```

4. Introduce `/new` y pulsa <kbd>Enter</kbd> para iniciar una sesión nueva.
5. Solicita el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, localiza los archivos necesarios y crea el código.

## Revisar las diferencias

Todos los cambios generados por IA deben revisarse antes de combinarlos. Introduce `/diff` y examina los archivos modificados.

La modificación debería mostrar el valor `starRating` en cada tarjeta y la alternativa "No rating yet" cuando el valor sea `null`. Los nombres de archivos, funciones y fragmentos de código permanecen sin cambios.

## Comprobar los cambios

Revisa las pruebas automatizadas antes de abrir el navegador. Confirma que cubren un `starRating` numérico y el caso `null`. Si falta una dependencia o se omite una comprobación, revisa las solicitudes de instalación antes de aprobarlas.

Pide a Copilot que inicie la aplicación y muestre el sitio mediante el puerto reenviado de Codespaces:

```plaintext
Start the app so I can verify the star ratings in my browser.
```

Cuando Codespaces indique que el puerto está disponible, selecciona **Open in Browser** y confirma que las tarjetas muestran las puntuaciones.

## Abrir y combinar tu primera PR

1. Pide a Copilot que cree la solicitud de incorporación de cambios.
2. Revisa la PR y sus comprobaciones.
3. Espera a que finalicen las comprobaciones necesarias.
4. Combina la PR cuando estés conforme con el cambio.

## Resumen y pasos siguientes

Has iniciado tu primera conversación con un agente y publicado tu primer cambio.

- has iniciado una conversación en Copilot CLI;
- has pedido al agente un cambio pequeño y específico;
- has revisado el cambio con `/diff`;
- has ejecutado la aplicación y comprobado las valoraciones;
- has creado y combinado tu primera PR.

Después, [partirás de la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson].

## Recursos

- [Acerca de Copilot CLI][about-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[prior-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
