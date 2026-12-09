---
title: "Ejercicio 2 - Agente nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

La mayoría de las organizaciones tiene deuda técnica: problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes pendientes en el listado de tareas por falta de tiempo. El agente nube de GitHub Copilot está diseñado para actualizar código y añadir funcionalidad de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios en borrador lista para revisión humana.

Explorarás con el agente nube:

- cómo personalizar el entorno de generación de código;
- cómo mantener las operaciones seguras;
- la importancia de delimitar claramente las incidencias;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere abordar deuda técnica. La documentación de la primera versión quedó incompleta y se necesita documentación TSDoc en las funciones exportadas.

Además, el equipo de diseño quiere que cada página de detalles de juego muestre otros juegos de la misma categoría. No necesita una implementación perfecta todavía; solo necesita algo utilizable para probar la experiencia de usuario.

Ambas tareas son buenas candidatas para el agente nube, ya que pueden ejecutarse de forma asincrónica mientras el desarrollador se ocupa de otros trabajos.

## Presentar el agente nube de GitHub Copilot

El [agente nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) puede realizar tareas en segundo plano como lo haría un desarrollador. Puedes [asignarle una incidencia de GitHub][assign-issue]. Una vez asignada, Copilot crea una PR en borrador, prepara un entorno y comienza el trabajo. Puedes consultar la sesión mientras está en curso o después de completarla.

## Importancia de las instrucciones bien delimitadas

No existe una magia que permita omitir el razonamiento. Incluso las operaciones aparentemente sencillas pueden ser complejas al examinar sus detalles. [Delimita bien las tareas del agente nube][cloud-agent-best-practices] y trátalo como a un compañero de programación con IA. Trabaja por etapas, aprende y ajusta el alcance.

## Instrucciones personalizadas del repositorio

Antes de asignar trabajo al agente nube, revisa las instrucciones incluidas en el repositorio:

- `.github/copilot-instructions.md`: revisa **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignemos la incidencia `Code lacks documentation`, observa los comentarios TSDoc y los encabezados de archivo en la PR generada.

## Preparar el entorno de desarrollo

Crear código requiere dependencias y scripts de preparación. El agente nube utiliza [GitHub Actions][github-actions]. Puedes personalizar el entorno mediante el flujo de trabajo `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que Copilot empiece.

El laboratorio ya configura Node.js, dependencias npm, navegadores de Playwright y la base de datos SQLite migrada y poblada:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed database
        run: npm run db:setup
```

## Añadir documentación

La falta de documentación es deuda técnica que puede ralentizar el mantenimiento. Copilot puede resolver esta tarea en segundo plano.

1. Abre tu repositorio en github.com.
2. Selecciona **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Pon el título `Code lacks documentation`.
5. Usa esta descripción:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Crea la incidencia.
7. Selecciona **Assign to Copilot** y después **Assign**.
8. Abre la PR generada y supervisa su sesión.

> [!NOTE]
> Puede tardar varios minutos en preparar el entorno y comenzar el trabajo.

## Añadir una sección de juegos relacionados

Vamos a asignar una segunda tarea al agente nube.

1. Abre una incidencia nueva.
2. Pon el título `Show related games on the game details page`.
3. Usa esta descripción:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Crea la incidencia y asígnala a Copilot.

Copilot trabajará en segundo plano. Puedes revisar el progreso y esperar a que termine antes de examinar la solución.

## Resumen y siguientes pasos

Has aprendido a asignar incidencias al agente nube y a supervisar su trabajo asincrónico.

Ahora puedes [crear y utilizar agentes personalizados][next-lesson].

## Recursos

- [Acerca del agente nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del entorno del agente nube][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
