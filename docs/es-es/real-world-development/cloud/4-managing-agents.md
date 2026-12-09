---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente nube de Copilot que asumiera tres tareas distintas centradas en mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente nube está diseñado para funcionar de forma asincrónica y autónoma, también es importante poder supervisar estas tareas.

Tienes varias herramientas disponibles para gestionar las tareas asignadas al agente nube, incluida la [página de agentes][agents-page] en GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios (PR) abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente nube.
- orientarás una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo consideró adecuado añadir también un modo claro. Como ya se estaba trabajando en actualizar el estilo del sitio y añadir controles de alternancia, parecía lógico incorporar esta funcionalidad. Quieres orientar el trabajo del agente para que añada tanto el modo claro como el alto contraste.

## Revisar las tareas del agente nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente nube de Copilot.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas en el panel principal y en el panel izquierdo. Deberías ver las tareas asignadas a Copilot, como:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas realizadas por Copilot, que pueden incluir:
   - extraer el código del repositorio;
   - crear el entorno de trabajo de Copilot;
   - configurar servidores MCP;
   - realizar los distintos pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque aplicado.

4. Observa también el panel de solicitudes de incorporación de cambios (PR) que aparece a la derecha. Permite ver la PR y los archivos modificados para una supervisión adicional.

## Orientar el agente nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el control de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la incorporación de un modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha completado la configuración y comenzado el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, añade la siguiente indicación:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de la tarea del agente nube con el diálogo de orientación destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo.

## Deja que Copilot haga su trabajo

Como antes, Copilot empezará a trabajar en la tarea actualizada e incorporará la nueva solicitud a su flujo después de completar el paso concreto que estuviera realizando al recibir el mensaje.

Como antes, el proceso tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo aprendido y explorado hasta ahora.

## Resumen y siguientes pasos

Esta lección presentó la página de agentes de Copilot, tu centro principal para supervisar y orientar las tareas del agente nube de GitHub Copilot. Desde este centro de control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o proporcionar orientación adicional.

Has explorado estos conceptos:

- el centro de control y la página de agentes para supervisar las tareas del agente nube;
- la redirección de una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot completa el trabajo en las funciones de accesibilidad, ahora puedes pasar a [iterar sobre las solicitudes de incorporación de cambios que creó Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
