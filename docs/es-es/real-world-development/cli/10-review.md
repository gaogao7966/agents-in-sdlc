---
title: "Lección 10 - Resumen y siguientes pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, dos solicitudes de incorporación de cambios, personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo de trabajo continuo de Tailspin Toys. Has:

- preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado creada previamente.
- añadido valoraciones con estrellas, revisado el resultado en un navegador reenviado y fusionado manualmente tu primera solicitud de incorporación de cambios (PR).
- comenzado desde la incidencia de filtrado, definido el enfoque en el modo Plan, creado la función en el modo Autopilot y revisado el resultado en el modo Interactivo.
- orientado al agente mediante instrucciones personalizadas y personalizado la habilidad existente `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- añadido el servidor Model Context Protocol (MCP) de Playwright y utilizado para explorar el filtrado en un navegador real.
- creado y seleccionado un agente personalizado de aseguramiento de la calidad (QA) para evaluar requisitos, cobertura, resultados de habilidades y evidencia del navegador.
- revisado el cambio completo de filtrado y autorizado Agent Merge para la PR de filtrado.
- explorado comandos rápidos para contexto, modelos, compartición y delegación opcional a la nube.

## Qué has entregado

El taller tiene dos hitos de PR, cada uno en su propia rama a partir de `main` actualizado:

1. **Valoraciones con estrellas:** muestra el `starRating` existente y un estado explícito de «sin valorar» en las tarjetas de juego.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la función, personaliza el informe de `quality-checks`, crea un perfil de QA e incluye las pruebas correspondientes.

Desde la planificación del filtrado hasta la apertura de su PR, has utilizado la misma conversación y rama. Hemos combinado ese trabajo en una sola PR para simplificar el taller.

## Diferentes tipos de comprobación

Has comprobado el código de varias formas: pruebas automatizadas, tu propia inspección en el navegador y la exploración del navegador que Copilot realizó mediante MCP. La habilidad `quality-checks` ejecutó las pruebas unitarias, el lint y las comprobaciones de tipos e informó de los resultados con el nuevo formato. QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de crear la PR.

Las pruebas añadidas deben cerrar carencias reales; una ejecución de QA que no necesite nuevas pruebas puede ser correcta. Revisa el código y la evidencia antes de autorizar la fusión y actualiza la evidencia afectada después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado un servidor MCP. Reutiliza estas personalizaciones entre conversaciones y ajústalas a las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especializadas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Utiliza **Plan** para estudiar un enfoque antes de construir, **Interactive** para mantenerte informado sobre cambios centrados y **Autopilot** para tareas bien definidas. Elige un modelo más rápido para modificaciones rutinarias y uno más capaz para trabajos complejos.

El contexto sigue importando tanto como la infraestructura. Describir claramente *qué* quieres construir, *por qué* y *cómo* cambia de forma significativa el resultado.

## Más por explorar

Has cubierto el flujo de trabajo principal. Otras funciones de CLI que merece la pena conocer:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para reflexionar sobre un problema y obtener otra perspectiva.
- `/fleet` para orquestar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea al agente nube de Copilot.

## Siguientes pasos

¡La mejor forma de mejorar con cualquier herramienta es seguir utilizándola! Úsala para código de producción, proyectos personales o la pequeña aplicación que llevas años teniendo en mente sin terminar. Comparte lo aprendido con tu equipo y aprende de sus experiencias. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde la terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
