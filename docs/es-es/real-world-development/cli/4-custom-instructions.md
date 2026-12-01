---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que Copilot ha utilizado, añadirás un estándar de documentación y lo aplicarás a tu código.

En esta lección:

- explorarás cómo las instrucciones del repositorio y los archivos de instrucciones con ámbito por ruta llegan al agente.
- actualizarás el archivo de instrucciones para garantizar que se respeten los estándares de programación.
- comprobarás el impacto de los archivos de instrucciones en el código.

## Escenario

Como corresponde a un buen equipo de desarrollo, Tailspin Toys dispone de directrices y requisitos para las prácticas de desarrollo. Incluyen:

- Los comentarios deben explicar la intención y las decisiones no evidentes, no repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su propósito, parámetros y valores de retorno con TSDoc/JSDoc, incluida la inyección de `db` cuando proceda.
- Los componentes reutilizables de Astro deben documentar sus contratos de `Props` y mantener actualizados los comentarios al modificar el código relacionado.
- Deben conservarse las directrices existentes de formato y lint.

Mediante archivos de instrucciones garantizarás que Copilot reciba la información adecuada para realizar las tareas conforme a estas prácticas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos.

Existen dos tipos:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **todas** las solicitudes del repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que proporciona directrices para determinados lenguajes, tipos de archivo o tareas.

> [!NOTE]
> Otros formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de utilizar un formato concreto.

## Explorar los archivos de instrucciones del proyecto

El proyecto inicial ya incluye varios archivos de instrucciones.

1. Vuelve a tu codespace.
2. En el editor de Codespaces, abre `.github/copilot-instructions.md`.
3. Revisa la descripción breve del proyecto y sus directrices de programación. Se aplican a todas las interacciones con Copilot en este repositorio.
4. Abre `.github/instructions` y explora los archivos. Encontrarás instrucciones para Astro, la capa de datos Drizzle, las pruebas y otros aspectos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo`, que determina mediante un patrón glob qué archivos reciben las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

## Actualizar las instrucciones con las directrices del equipo

Los archivos existentes son un buen comienzo, pero falta una directriz. Añade TSDoc a todo el TypeScript nuevo.

1. En `.github/copilot-instructions.md`, busca la sección **Code formatting guidance**, alrededor de la línea 35.
2. Añade el siguiente texto como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guarda automáticamente.

## Utilizar la directriz actualizada

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación y reanúdala para que Copilot parta de las nuevas directrices sin perder el contexto de la funcionalidad.

1. Si sigue abierta la conversación de filtrado, introduce `/exit` para cerrarla.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` está activa.
3. Pide a Copilot que aplique la nueva directriz:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Confirma que los comentarios TSDoc explican el código con precisión.

## Resumen y pasos siguientes

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu funcionalidad.

- has explorado cómo las instrucciones del repositorio y los archivos con ámbito por ruta llegan al agente;
- has actualizado las instrucciones para garantizar que se respeten los estándares de programación;
- has comprobado el impacto de las instrucciones en el código.

Después, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para ejecutar lint y pruebas de forma coherente.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Procedimientos recomendados para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot, una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
