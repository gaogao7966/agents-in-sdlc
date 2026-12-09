---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados de IA adaptados a tareas o ámbitos concretos del flujo de desarrollo. Al definirlos en archivos Markdown dentro de `.github/agents`, puedes proporcionar a Copilot instrucciones específicas, buenas prácticas, patrones de código y conocimiento del dominio.

Los archivos se encuentran en `.github/agents` o globalmente en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con `name` y `description`, seguido de un mensaje que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] usan Markdown e indican a la IA cómo realizar operaciones. La diferencia principal es que el agente personalizado actúa como trabajador y las habilidades son herramientas.

Los agentes personalizados pueden orquestar habilidades y otros agentes. En este laboratorio, el agente de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad y puede utilizar habilidades de flujo de trabajo o de pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para adaptarlo a tu entorno y escenario.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere garantizar que su plataforma de financiación colectiva sea accesible para todos. El equipo de diseño ha solicitado implementar un modo de alto contraste que los usuarios puedan activar y desactivar.

En este ejercicio:

- revisarás un agente personalizado existente de accesibilidad;
- utilizarás el agente en Copilot Chat para implementar el modo de alto contraste.

## Revisar el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Revisa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

3. Revisa las siguientes secciones:
   - responsabilidades principales para crear un sitio accesible;
   - buenas prácticas de accesibilidad;
   - ejemplos HTML, CSS y JavaScript;
   - errores comunes.

## Crear una rama

Crea una rama independiente para el trabajo de accesibilidad:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

## Utilizar el agente personalizado en Copilot Chat

VS Code muestra todos los agentes definidos en `.github/agents` en el selector de agentes de Copilot Chat.

> [!TIP]
> **Abrir Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

1. Selecciona **Agent** en el selector si aún no está seleccionado.

   ![Captura del selector de agentes](../../../_images/shared-chat-mode-selector.png)

2. Abre el selector de agentes y elige **Accessibility agent**.
3. Envía esta indicación:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el código, propondrá cambios y los aplicará a los archivos.
5. Cada edición aparecerá en el chat con su ruta y diff.
6. El indicador **Files changed** se actualizará con el conjunto de archivos modificados.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot editará componentes Astro, CSS y pruebas relacionadas.

Revisarás y orientarás este trabajo en el siguiente ejercicio.

## Resumen y siguientes pasos

Has explorado los agentes personalizados de GitHub Copilot y cómo permiten codificar la experiencia y los estándares del equipo en asistentes reutilizables.

En esta lección has aprendido a:

- definir agentes personalizados;
- utilizarlos en el modo agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisando los cambios y añadiendo el modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
