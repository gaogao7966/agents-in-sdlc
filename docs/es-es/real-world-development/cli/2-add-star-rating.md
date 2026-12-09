---
title: "Lección 2 - Añadir valoraciones con estrellas: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juego, revisarlo en un navegador reenviado y fusionarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar tu primer cambio en el proyecto. Lo mantendrás pequeño: los juegos ya tienen una valoración con estrellas en sus datos, pero las tarjetas de juego de la página de inicio todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada de Copilot en una rama de características.
- pedirás al agente que realice un cambio pequeño en el proyecto.
- revisarás el cambio con `/diff`.
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado.
- abrirás y fusionarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, que ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de juego de la página de inicio solo muestran el título, la categoría, el editor y la descripción. Como calentamiento, harás que el agente muestre la valoración existente en cada tarjeta: un cambio pequeño y autocontenido, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git activas en tu terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas te permiten volver a la misma conversación más tarde, mientras los archivos y la rama siguen siendo estado normal de Git en el disco.

Dentro de una conversación verás tres elementos: tus indicaciones y las respuestas del agente, la actividad de herramientas mientras explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

Vamos a iniciar una conversación nueva para comenzar a implementar la función.

1. Vuelve a tu Codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Si todavía no está abierto, inicia Copilot con el siguiente comando:

   ```bash
   copilot --yolo
   ```

4. Asegúrate de iniciar una sesión nueva mediante el comando rápido `/new` y pulsa <kbd>Enter</kbd>.
5. Utiliza la siguiente indicación para solicitar el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, encuentra los archivos utilizados para mostrar los detalles del juego y crea el código necesario. ¡Ya has añadido una función nueva con Copilot CLI!

## Revisa el diff

Todos los cambios generados por IA deben revisarse antes de fusionarse, incluso los pequeños. Vamos a explorar los cambios directamente en Copilot CLI.

1. Introduce `/diff` y inspecciona todos los archivos modificados.
2. Confirma que la tarjeta de juego muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones ejecutadas por Copilot y pídele que corrija cualquier fallo.
5. Cuando termines la revisión, pulsa <kbd>Esc</kbd> para salir de la pantalla de diferencias.

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de IA generativa, es probabilístico en lugar de determinista, el código exacto puede variar. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprueba los cambios

Por supuesto, no debemos limitarnos a leer el código y asumir que funciona. Vamos a pedir a Copilot que inicia la aplicación para poder examinar la interfaz de usuario (UI) actualizada en el navegador reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas de juego muestran las valoraciones sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y fusiona tu primera solicitud de incorporación de cambios

¡Ya has creado la función! Ahora es el momento de crear una solicitud de incorporación de cambios (PR) para fusionar el código nuevo en el proyecto.

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI envía la confirmación existente al crear la PR y muestra la URL de la PR.
3. Abre la PR manteniendo pulsado <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la URL mostrada por Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando esté listo, selecciona **Merge pull request** y confirma la fusión.
6. Vuelve a tu Codespace y sal de Copilot CLI con `/exit`.
7. Actualiza tu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y siguientes pasos

¡Enhorabuena! ¡Has entregado tu primer cambio con GitHub Copilot CLI! Concretamente:

- has iniciado una conversación centrada de Copilot en una rama de características.
- has indicado al agente que realice un cambio pequeño en las tarjetas de juego.
- has revisado el cambio con `/diff`.
- has ejecutado la aplicación para confirmar la valoración con estrellas en un navegador reenviado.
- has abierto y fusionado tu primera solicitud de incorporación de cambios.

A continuación, [comenzarás desde la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para crear una función mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
