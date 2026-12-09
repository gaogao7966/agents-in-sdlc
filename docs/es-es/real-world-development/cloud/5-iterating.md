---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidad. Pediste a Copilot que añadiera documentación al código, que construyera una función de juegos relacionados para el equipo de diseño y que implementara funciones de accesibilidad, incluidos los controles de modo de alto contraste y modo claro. Vamos a explorar los cambios de código y, si es necesario, proporcionar comentarios a Copilot para mejorar su trabajo.

### Escenario

Como se ha indicado varias veces, los fundamentos del diseño de software y de DevOps no cambian con la incorporación de la IA generativa. Siempre queremos revisar el código generado y seguir el proceso normal de DevOps. Teniendo esto presente, revisemos las propuestas de GitHub Copilot para crear la documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente nube de GitHub Copilot

Como el agente nube de Copilot realiza las tareas de forma asincrónica y sin supervisión, existen determinadas restricciones de seguridad para mantenerlo todo protegido:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura exclusivamente a la rama que utilizará para el código.
- El agente nube se ejecuta dentro de GitHub Actions, donde crea un entorno separado y efímero.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de ejecutarse.
- El [acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios (PR) generada por el agente nube de GitHub Copilot: la incorporación de documentación al código. Realizarás esta tarea mediante la interfaz estándar de PR de GitHub.com.

> [!NOTE]
> Al explorar la PR puede aparecer una advertencia de que GitHub Copilot está bloqueado por un cortafuegos. Esto **es esperable**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el cortafuegos del agente nube de Copilot][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes de incorporación de cambios.
3. Abre la solicitud cuyo título sea parecido a **Add missing documentation** o algo similar.

> [!NOTE]
> Si Copilot sigue trabajando en la tarea, la PR contendrá la etiqueta **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos, así que puedes hacer una pausa o reflexionar sobre lo aprendido hasta ahora.

4. Cuando la PR esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que incluye los comentarios TSDoc y otra documentación recién creados. Los cambios exactos pueden variar.

   Al revisar los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios. Proceden de los archivos de instrucciones personalizados que revisaste al comienzo del Ejercicio 2.

6. Una vez revisadas las actualizaciones y confirmado que todo es correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo esperando aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían entrar en cola en la sección de comprobaciones de la PR. Si todo va bien, verás que pasan las comprobaciones del proyecto para la aplicación Astro única. El proceso puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una PR no es solo un proceso unidireccional. También puedes mencionar a Copilot en comentarios, como a otros miembros del equipo, dentro de la PR o en comentarios en línea sobre el código. Copilot verá estos comentarios y iniciará otra sesión para atenderlos. Debido a los resultados no deterministas, no podemos ofrecer texto prescriptivo sobre qué pedir. Algunas ideas de actualizaciones que puedes solicitar a Copilot son:

- añadir encabezados de comentarios al comienzo de cada archivo de código con una breve descripción de su función;
- añadir comentarios TSDoc a los archivos TypeScript y Astro;
- crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y menciona a **@copilot**, como harías con cualquier usuario. Utiliza una de las ideas anteriores o otra mejora que quieras ver en el código.
2. Selecciona **View Session** para observar cómo Copilot realiza el trabajo. Verás que inicia una sesión nueva para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la PR.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya completado los cambios, debería aparecer una confirmación nueva en la PR.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés satisfecho. Cuando lo estés, convierte la PR de borrador a lista para revisión y fusiónala en la rama principal.

![Convertir la PR a lista](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Volvamos a la PR que Copilot generó para resolver la incidencia sobre mostrar juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea parecido a **Show related games on the game details page**.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y confirmado que todo es correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo esperando aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Los flujos de trabajo deberían entrar en cola en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro única deben superar.
9. **Opcional:** Puedes cambiar a esta rama en tu Codespace para realizar una prueba manual de la función de juegos relacionados:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

¡Copilot ha creado la función de juegos relacionados! Como antes, puedes trabajar de forma iterativa con el agente nube de Copilot para solicitar actualizaciones. Por ejemplo, podrías pedir que se modifique cuántos juegos relacionados se muestran o que se añadan encabezados de comentarios y comentarios TSDoc. Puedes hacer estas solicitudes mediante un comentario nuevo en la pestaña **Conversation**.

## Revisar las funciones de accesibilidad

Por último, revisemos las funciones de accesibilidad implementadas con el agente personalizado de accesibilidad. Esta PR debe incluir tanto el modo de alto contraste asignado en el Ejercicio 3 como el modo claro solicitado en el centro de control en el Ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea parecido a **Add high contrast mode to website**.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Revisa la implementación prestando especial atención a:
   - los componentes de UI de alternancia entre modos;
   - el uso de almacenamiento local para conservar las preferencias;
   - los cambios de CSS o estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación por teclado;
   - el código JavaScript/TypeScript que gestiona el cambio de modo.
6. Cuando hayas revisado las actualizaciones y confirmado que todo es correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo esperando aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían entrar en cola en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto deben superar.
10. **Opcional:** Puedes cambiar a esta rama en tu Codespace para probar manualmente las funciones de accesibilidad:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Después, inicia la aplicación y prueba los controles de modo de alto contraste y modo claro en el navegador para comprobar que funcionan como se espera y permanecen tras recargar la página.

Observa cómo el agente personalizado de accesibilidad orientó a Copilot para implementar estas funciones siguiendo las mejores prácticas de accesibilidad. Si encuentras problemas o mejoras, puedes mencionar a **@copilot** en un comentario para solicitar actualizaciones, como hiciste con las PR anteriores.

## Ejercicio opcional: sigue delegando

El agente nube funciona mejor cuando puedes entregarle elementos reales del listado de pendientes y dedicar tu atención a otra tarea. Para adquirir el hábito, crea algunas incidencias adicionales en tu repositorio y asígnalas a Copilot:

- crea un formulario de interés de patrocinadores en la página de detalles del juego;
- implementa la paginación en la página de listado de juegos;
- añade validación de entrada y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el entorno del agente nube. En estas lecciones:

- **Inspeccionaste los archivos de instrucciones personalizadas incluidos en el repositorio** para ver su efecto en la salida del agente nube.
- **Asignaste incidencias al agente nube de Copilot** y observaste cómo configuró su entorno, planificó y ejecutó el trabajo de forma asincrónica.
- **Creaste y utilizaste un agente personalizado** de accesibilidad para añadir controles de modo de alto contraste y modo claro.
- **Usaste la página de agentes de Copilot como centro de control** para supervisar y orientar la sesión de accesibilidad.
- **Revisaste e iteraste sobre las PR del agente nube**, mencionando a `@copilot` para solicitar cambios y aprobando flujos de trabajo.

## Revisión y siguientes pasos

Has completado el entorno del agente nube. Si quieres seguir explorando, los otros entornos complementan lo practicado aquí:

- 🖥️ **[Entorno de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde el IDE.
- 💻 **[Entorno de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agentes, un agente personalizado de QA, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia el agente nube.

En tu propio repositorio, prueba estas ideas:

- asigna al agente nube una incidencia de refactorización o cobertura de pruebas;
- crea un agente personalizado para otro ámbito;
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del entorno del agente nube de Copilot][cloud-agent-best-practices]
- [Configuración del cortafuegos del agente nube de Copilot][agent-firewall]

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
