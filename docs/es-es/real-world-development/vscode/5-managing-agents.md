---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando pones a GitHub Copilot en modo agente, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo ocurre en tu máquina en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramienta y cada edición de archivo. Puedes revisar cada diff, aceptar o rechazar cambios individuales y orientar la conversación con indicaciones de seguimiento.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las modificaciones propuestas;
- orientarás al agente a mitad de sesión para añadir el modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras avanza el trabajo, el equipo de diseño ha solicitado también un control de modo claro para las personas que encuentran demasiado oscuro el tema predeterminado. En lugar de iniciar una conversación nueva, orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso del agente: archivos explorados, comandos ejecutados y modificaciones propuestas. Cada edición aparece en línea con un diff y los controles **Keep** y **Undo**.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat y observa las llamadas a herramientas. Verás lecturas, modificaciones y comandos de terminal.
3. Cuando el agente propone una edición:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertirlo y permitir que el agente vuelva a intentarlo.
4. También puedes abrir el indicador **Files changed** para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta solicita permiso, por ejemplo para ejecutar un comando de terminal, el agente se detendrá y mostrará una solicitud **Allow**. Aprueba solo los comandos que te parezcan adecuados.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resume los cambios.

## Orientar al agente para añadir el modo claro

Ahora extenderás la misma conversación para añadir el control de modo claro.

1. Envía esta indicación de seguimiento:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente continuará desde el trabajo realizado y propondrá las modificaciones necesarias para el modo claro.
3. Revisa cada edición nueva con **Keep** o **Undo**.
4. Si el agente toma una dirección no deseada, deténlo con el botón **Stop** y envía una indicación aclaratoria.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Usa indicaciones de seguimiento para solicitar ajustes, corregir el rumbo o ampliar el alcance.

## Revisar el conjunto de archivos modificados

Antes de confirmar el trabajo, realiza una revisión rápida:

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos modificados.
3. Abre algunos archivos y examina sus diffs. Confirma que se mantienen las prácticas de accesibilidad: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel Source Control.

## Resumen y siguientes pasos

Has utilizado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso, revisando cada edición, aceptando o rechazando cambios y enviando indicaciones de seguimiento sin perder el contexto.

En esta lección has explorado:

- supervisar el trabajo de un agente en tiempo real;
- aceptar o rechazar modificaciones individuales;
- orientar una sesión mediante indicaciones de seguimiento.

En el [siguiente ejercicio][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
