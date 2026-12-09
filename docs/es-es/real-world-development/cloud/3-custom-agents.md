---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes de IA especializados para tareas o ámbitos concretos. Al definirlos mediante archivos Markdown en `.github/agents`, puedes proporcionar instrucciones específicas, buenas prácticas y patrones de código. Los equipos pueden codificar su experiencia en agentes reutilizables: un agente de accesibilidad, un agente de seguridad o un agente de pruebas.

Cada agente personalizado se define en Markdown dentro de `.github/agents` o globalmente en `~/.copilot/agents`. El archivo tiene frontmatter YAML con `name` y `description`, seguido de un mensaje que define el comportamiento e las instrucciones.

### Agentes personalizados frente a habilidades

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] se basan en archivos Markdown y indican a la IA cómo realizar operaciones. Un agente personalizado es el trabajador y las habilidades son herramientas.

En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio siguiendo las directrices de accesibilidad. Puede utilizar habilidades como un flujo de revisión de PR o una habilidad para ejecutar pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar el enfoque adecuado.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Explorarás:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys se ha comprometido a garantizar que su plataforma sea accesible para todos los usuarios. Algunos usuarios consideran difícil leer el tema oscuro actual debido al contraste insuficiente. El equipo de diseño ha solicitado un modo de alto contraste que pueda activarse y desactivarse.

Utilizarás un agente personalizado para generar esta funcionalidad.

## Revisar el agente personalizado de accesibilidad

Ya existe un agente personalizado de accesibilidad:

1. Vuelve al Codespace.
2. Abre `.github/agents/accessibility.md`.
3. Observa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio.

4. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos HTML/CSS/JavaScript y los errores comunes.

## Crear y asignar una incidencia

Mission Control es el centro desde el que trabajas con todos los agentes del entorno.

1. Abre tu repositorio.
2. Selecciona **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Pon el título `Add high contrast mode to website`.
5. Usa esta descripción:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Crea la incidencia.
7. Selecciona **Assign to Copilot**.
8. Elige **Accessibility agent** en la lista de agentes personalizados.

   ![Captura de la asignación con el agente de accesibilidad](../../../_images/ex5-select-custom-agent.png)

9. Selecciona **Assign**.
10. Copilot comenzará a trabajar en segundo plano.

## Resumen y siguientes pasos

Has explorado los [agentes personalizados][custom-agents] y cómo permiten codificar la experiencia y los estándares del equipo en asistentes reutilizables.

Ahora puedes pasar a [supervisar y orientar la sesión del agente][next-lesson] desde el centro de control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparación de agentes personalizados en una organización][org-custom-agents]
- [Preparación de agentes personalizados en una empresa][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
