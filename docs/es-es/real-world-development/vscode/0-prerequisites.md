---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios de VS Code, prepara el entorno: crearás una copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y comprobarás que GitHub Copilot Chat esté activo.

## Configurar el repositorio del laboratorio

1. En una nueva ventana del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. De lo contrario, crea el repositorio en una organización con acceso a GitHub Copilot.

   ![Configuración del repositorio](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio (**organization-or-user-name/repository-name**).

> [!NOTE]
> Al crear el repositorio a partir de la plantilla, se crea automáticamente una lista de incidencias de trabajo pendiente. Trabajarás con ellas durante todo el taller.

## Crear un codespace

[GitHub Codespaces][codespaces] proporciona un entorno de desarrollo alojado en la nube.

1. Abre el repositorio creado.
2. Selecciona el botón verde **Code**.
3. Abre la pestaña **Codespaces** y selecciona **+**.

   ![Crear un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Mantén el codespace abierto en una pestaña del navegador y volverás a él en el siguiente ejercicio.

> [!NOTE]
> El taller puede ejecutarse en un codespace o en un [contenedor de desarrollo][dev-containers] local. Si prefieres trabajar localmente, abre el repositorio en VS Code y selecciona **Reopen in Container**.

## Utilizar Copilot Chat y el modo agente

La extensión **GitHub Copilot Chat** debe estar instalada y autenticada.

1. Vuelve al codespace.
2. Si Copilot Chat no aparece a la derecha del editor, selecciona su icono en la barra superior.
3. Envía «Hello world» en Copilot Chat.
4. Si se solicita, inicia sesión en tu cuenta de GitHub.

   ![Solicitud de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumen

Has creado una copia del repositorio y preparado el codespace que utilizarás para desarrollar.

## Siguiente paso

Continúa con el [Ejercicio 1: Instrucciones personalizadas][next-lesson] para enseñar a Copilot las convenciones del proyecto.

## Recursos

- [Información general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
