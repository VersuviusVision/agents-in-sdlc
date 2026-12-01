---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Los [archivos de instrucciones][instruction-files] permiten comunicar a Copilot cómo quiere el equipo que se escriba el código.

En este ejercicio:

- explorarás las instrucciones del repositorio y las instrucciones con ámbito por ruta;
- generarás el primer fragmento de datos para el filtrado;
- añadirás un estándar global y volverás a ejecutar la misma indicación;
- confirmarás las instrucciones y el fragmento para que el siguiente ejercicio pueda utilizarlos.

> [!CAUTION]
> El código generado puede variar. El objetivo es observar el cambio de comportamiento después de actualizar las instrucciones, no obtener una salida idéntica.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot.

- `.github/copilot-instructions.md` contiene información global del repositorio.
- `.github/instructions/*.instructions.md` contiene directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Las instrucciones se utilizan para la generación de código en Copilot Chat. Copilot admite otros formatos, como `AGENTS.md` y `CLAUDE.md`.

## Escenario

Tailspin Toys tiene estas prácticas:

- La capa de datos necesita pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y una apariencia moderna.
- El código debe documentarse con comentarios TSDoc.
- Cada archivo debe incluir una cabecera que explique su propósito.

## Explorar las instrucciones

1. Abre `.github/copilot-instructions.md` y revisa sus secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
2. Abre `.github/instructions`.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y ejemplos.

> [!NOTE]
> La sección **Code formatting requirements** todavía no exige documentación dentro del código. Después añadirás reglas para comentarios TSDoc y cabeceras de archivo.

## Crear una rama

1. Vuelve al codespace.
2. Abre un terminal y crea una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Ejecutar Copilot antes de actualizar las instrucciones

1. Abre Copilot Chat y selecciona **New Chat**.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el selector.
4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot podrá modificar el archivo y sus pruebas. Comprueba si falta documentación TSDoc o una cabecera de archivo.

## Añadir un nuevo estándar

Abre `.github/copilot-instructions.md`, busca **Code formatting requirements** y añade:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda el archivo.

## Repetir la indicación

1. Abre un chat nuevo.
2. Repite la misma indicación para `src/lib/publishers.ts`.
3. Comprueba que el archivo incluye una cabecera y comentarios TSDoc similares a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

## Confirmar y publicar

1. Revisa los cambios:

   ```bash
   git status
   ```

2. Prepara y confirma:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. Pide a Copilot que cree una PR desde la rama actual y la relacione con la incidencia correspondiente.
4. Después pide que combine la PR y vuelva a `main` localmente.

## Resumen y pasos siguientes

Has explorado cómo las instrucciones llegan a Copilot y has aplicado un nuevo estándar al código.

Después, pondrás esas instrucciones en práctica en el [modo agente][next-lesson].

## Recursos

- [Personalización de GitHub Copilot][instruction-files]
- [Procedimientos recomendados para instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://awesome-copilot.github.com/
