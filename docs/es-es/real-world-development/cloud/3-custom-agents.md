---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes de IA especializados para tareas o dominios concretos del flujo de desarrollo. Los agentes se definen mediante archivos Markdown en `.github/agents` y proporcionan instrucciones, prácticas recomendadas y conocimiento del dominio.

Cada archivo puede tener frontmatter YAML con `name` y `description`, seguido de un perfil que define su comportamiento.

### Agentes personalizados frente a habilidades

Un **agente personalizado** es el trabajador y las **habilidades** son herramientas que puede utilizar. Los agentes personalizados tienen su propio contexto y pueden coordinar habilidades e incluso otros agentes.

> [!NOTE]
> No existe una forma única correcta de crear un agente personalizado. Prueba e itera para adaptarlo a tu entorno.

Explorarás:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todas las personas. El equipo de diseño ha solicitado un modo de alto contraste que pueda activarse y desactivarse y que conserve la preferencia.

## Revisar el agente de accesibilidad

El repositorio ya incluye un agente personalizado de accesibilidad.

1. Abre `.github/agents/accessibility.md`.
2. Revisa el frontmatter YAML y sus campos `name` y `description`.
3. Examina las responsabilidades principales, las prácticas recomendadas, los ejemplos y los errores habituales.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

## Crear y asignar una incidencia

1. Abre tu repositorio y selecciona **Issues**.
2. Selecciona **New issue** y luego **Blank issue**.
3. Pon como título `Add high contrast mode to website`.
4. Como descripción:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Crea la incidencia.
6. Selecciona **Assign to Copilot** y elige **Accessibility agent**.
7. Selecciona **Assign**.

## Resumen y pasos siguientes

Has aprendido qué son los agentes personalizados y cómo asignarles una tarea.

Ahora [supervisarás y orientarás la sesión del agente][next-lesson] desde el panel de agentes.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar agentes personalizados en una organización][org-custom-agents]
- [Preparar agentes personalizados en una empresa][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
