---
title: "Ejercicio 3 - Probar la función con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Modo agente][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

Has creado la función de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. En lugar de navegar por la aplicación manualmente, conectarás el **servidor MCP de Playwright** y dejarás que Copilot controle un navegador real.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot;
- añadirás el servidor MCP de Playwright al entorno;
- pedirás a Copilot que pruebe el filtrado en un navegador;
- publicarás la rama y abrirás una PR.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente gana potencia cuando puede acceder a herramientas externas. MCP es la forma estándar de comunicarse con herramientas y servicios externos.

![Diagrama del modo agente y su interacción con el contexto, el modelo y las herramientas MCP](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Mediante MCP pueden acceder a información actualizada y realizar acciones en tu nombre.

Los servidores MCP actúan como puente entre el agente y las herramientas externas. Cada servidor representa un conjunto diferente de herramientas y recursos.

Existen varios servidores populares:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: permite gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: proporciona automatización de navegador mediante Playwright.

GitHub ofrece un [registro MCP][mcp-registry] para mejorar la detección y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica el editor y considera las implicaciones de seguridad antes de utilizarlos.

## Revisar la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en el entorno.

1. Abre `.vscode/mcp.json`.
2. Deberías ver el servidor `github` ya configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Esta entrada utiliza el [servidor MCP remoto de GitHub][remote-github-mcp-server], por lo que no necesitas instalar nada localmente.

## Añadir el servidor MCP de Playwright

Ahora añadirás un segundo servidor. El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador que puede controlar.

1. En `.vscode/mcp.json`, añade `playwright` junto a `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

El servidor `playwright` es local: VS Code lo inicia ejecutando `npx @playwright/mcp@latest`. El indicador `--headless` es necesario dentro de Codespaces, donde no hay interfaz gráfica.

> [!NOTE]
> Si Copilot indica que falta un navegador, pídele que ejecute `npx playwright install chromium`.

## Iniciar y confiar en el servidor

VS Code inicia los servidores MCP a demanda:

1. En `.vscode/mcp.json`, selecciona **Start** sobre `playwright` y confirma que la configuración es correcta.
2. Si VS Code solicita confianza en el servidor, revisa la configuración y confíala.

También puedes omitir este paso y dejar que VS Code lo inicie al utilizar sus herramientas por primera vez.

## Probar la función de filtrado

Con el servidor conectado y la aplicación ejecutándose, pide a Copilot que pruebe el filtrado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá el navegador mediante Playwright, realizará los pasos y mostrará un resumen. Compara el resultado con los criterios de aceptación de la incidencia. Si algo no coincide, pide correcciones antes de crear la PR.

> [!NOTE]
> La aplicación debe estar disponible en `http://localhost:4321`. Si detuviste el servidor de desarrollo, reinícialo antes de enviar la indicación.

## Publicar la rama y crear una solicitud de incorporación de cambios

1. Abre el panel **Source Control** y revisa los cambios.
2. Prepara los cambios seleccionando **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Captura del panel Source Control](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama.

## Crear la solicitud de incorporación de cambios

1. Abre Copilot Chat y selecciona **New Chat**.
2. Selecciona **Agent**.
3. Pide a Copilot:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecciona **Continue** cuando se requiera autorización.
5. Copilot buscará la incidencia y creará la PR.
6. Abre el enlace generado y revisa la PR, pero no la fusiones todavía.

## Resumen y siguientes pasos

En este ejercicio:

- aprendiste qué es MCP y cómo amplía Copilot;
- añadiste Playwright MCP;
- probaste el filtrado en un navegador;
- publicaste la rama y abriste una PR.

A continuación, [crearás un agente personalizado][next-lesson] para tareas centradas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué se habla de ello][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[mcp-registry]: https://github.com/mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
