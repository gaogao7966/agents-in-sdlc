---
title: "Ejercicio 2 - Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las modificaciones más sencillas suelen afectar a varios archivos y requieren ejecutar pruebas. Como desarrollador, tu flujo consiste en localizar los archivos necesarios, realizar cambios, ejecutar pruebas y corregir los errores encontrados. Este proceso puede ser largo.

Aquí es donde entra el modo agente de Copilot. Actúa con más autonomía dentro del IDE: explora la estructura del proyecto, realiza cambios coordinados, ejecuta tareas como pruebas y corrige errores detectados.

> [!NOTE]
> El modo agente y el agente nube ofrecen experiencias distintas. El modo agente trabaja dentro del IDE y permite ciclos rápidos de retroalimentación e interacción. El agente nube funciona de forma asincrónica como un miembro del equipo y se comunica mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente explora el proyecto, identifica archivos relevantes y realiza cambios coordinados;
- el modo agente implementa funciones nuevas en la UI y la capa de datos;
- revisar cambios y pruebas generadas antes de incorporarlos al código.

## Escenario

A medida que crece el catálogo de juegos, quieres permitir que los usuarios filtren por categoría y editor. Ya añadiste el ayudante de editores en el ejercicio anterior; ahora completarás la capa de datos, la UI y las pruebas con el modo agente.

## Ejecutar el sitio Tailspin Toys

Antes de modificar el proyecto, explora la funcionalidad actual del sitio.

Tailspin Toys es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar sus detalles. La aplicación única de Astro genera HTML estático en el momento de compilación. Las páginas consultan una base de datos SQLite local directamente desde el frontmatter mediante Drizzle ORM: no existe una API de servidor independiente ni un framework de UI de cliente. Los ayudantes reutilizables de acceso a datos están en `src/lib/` y cualquier interactividad se añade con scripts Astro pequeños mediante API estándar del DOM.

1. Vuelve a tu Codespace; deberías estar de nuevo en `main`.
2. Abre un terminal nuevo pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta:

   ```bash
   npm run dev
   ```

   Cuando Astro esté listo, verás una dirección similar a `http://localhost:4321`.

> [!NOTE]
> Si aparece un diálogo para abrir el navegador, ciérralo seleccionando **x**.

5. Mantén pulsado <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor en el terminal.

En Codespaces, la URL local se redirige automáticamente a `https://<nombre-del-codespace>-4321.app.github.dev/`, un túnel privado a tu codespace.

### Explorar el sitio

Las funciones principales son:

- **Página de inicio**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, muestra título, descripción, editor y categoría.

## Explorar el listado de pendientes con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat** para empezar una conversación limpia.

1. Selecciona **Agent** en el selector del chat. El agente planifica y aplica cambios, ejecuta comandos e invoca herramientas.

   ![Captura del selector de modo](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** si está disponible.
3. Pide a Copilot que muestre el listado de pendientes:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando.
5. Revisa la lista generada y observa cómo Copilot la prioriza según la utilidad para el usuario.

## Revisar los archivos de instrucciones

Antes de generar el código, revisa el archivo de instrucciones que proporcionará contexto a Copilot.

1. Abre `.github/instructions/ui.instructions.md`.
2. Observa la guía sobre arquitectura, diseño de componentes, prueba, accesibilidad y enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos y ejemplos. Las rutas son relativas a su ubicación, lo que permite reutilizar y dividir instrucciones complejas.

## Implementar el filtrado

Se necesitan al menos tres cambios:

- ampliar la lógica de filtrado en `src/lib/`;
- añadir o actualizar las pruebas;
- actualizar la página de juegos con la UI de filtrado.

Las pruebas deben ejecutarse y superar antes de fusionar el trabajo.

1. Continúa en la conversación actual o inicia otra con **New Chat**.
2. Selecciona **Add Context**, **Instructions** y el archivo `ui`.

   ![Captura de la selección del archivo de instrucciones UI](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** está seleccionado.
4. Confirma que **Claude Sonnet 4.5** está seleccionado.
5. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, encuentra los ayudantes, la UI y las pruebas, y empieza a modificarlos.

   ![Captura de Copilot explorando el proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede ejecutar varias tareas y tardar unos minutos. Los cambios aparecerán con controles **Keep** y **Undo**.

7. Selecciona **Continue** cuando se te solicite ejecutar las pruebas.

   ![Captura de la confirmación para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Pueden aparecer fallos temporales; Copilot los corregirá mediante iteraciones hasta completar la tarea.

   ![Captura de una sesión completa con el modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado.
10. Vuelve al navegador y prueba la nueva funcionalidad.
11. Cuando todo funcione y hayas revisado el código, selecciona **Keep**.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier herramienta de IA.

## Resumen y siguientes pasos

Has utilizado el modo agente de Copilot para añadir funciones a Tailspin Toys. Has aprendido a:

- implementar funciones en la UI y la capa de datos;
- explorar el proyecto y realizar cambios coordinados;
- revisar cambios y pruebas antes de fusionarlos.

Ahora, [probarás la función con Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.
