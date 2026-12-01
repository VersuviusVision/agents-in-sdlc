---
title: "Ejercicio 1 - Instrucciones personalizadas (Agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información adicional, ese contexto debe estar disponible. Los [archivos de instrucciones][instruction-files] permiten definir no solo *qué* quieres que haga Copilot, sino *cómo* quieres que lo haga.

En este ejercicio:

- explorarás cómo el contexto del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos con ámbito por ruta;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no realizarás una comparación inmediata antes/después. El agente en la nube trabaja de forma asincrónica en incidencias de GitHub, así que podrás revisar su influencia en las solicitudes de incorporación de cambios que genere.

## Archivos de instrucciones

### Escenario

Como corresponde a un buen equipo de desarrollo, Tailspin Toys dispone de directrices y requisitos:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar un tema oscuro y una apariencia moderna.
- El código debe incluir documentación mediante comentarios TSDoc.
- Cada archivo debe empezar con un bloque de comentarios que explique su propósito.

Los archivos de instrucciones garantizan que Copilot tenga la información necesaria para seguir estas prácticas.

Hay dos tipos:

- `.github/copilot-instructions.md`, enviado a todas las solicitudes del repositorio.
- `.github/instructions/*.instructions.md`, con directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Copilot admite otros formatos, como `AGENTS.md` y `CLAUDE.md`. Consulta la [referencia de compatibilidad][custom-instructions-support].

## Explorar las instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa su descripción del proyecto y las secciones **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y examina las instrucciones para Astro, Drizzle, pruebas y otros aspectos.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa su campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa sus referencias a otros archivos e instrucciones.

## Añadir un nuevo estándar

1. Desde tu codespace, crea una rama:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Busca la sección **Code formatting requirements**.
4. Añade directamente después de las directrices existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

## Confirmar, enviar y combinar la actualización

El agente en la nube lee las instrucciones de la rama objetivo de la incidencia. Para que las lea al trabajar en `main`, combina los cambios.

1. Prepara y confirma:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` y combínala.

> [!TIP]
> También puedes confirmar directamente en `main`, pero una rama permite reproducir un flujo de trabajo de proyecto real.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un nuevo estándar global. Verás este estándar reflejado en las solicitudes que genere el agente en la nube.

Después, [asignarás tu primera incidencia al agente GitHub Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Procedimientos recomendados para instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
