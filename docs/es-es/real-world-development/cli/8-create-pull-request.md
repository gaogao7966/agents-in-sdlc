---
title: "Lección 8 - Crear y fusionar la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas conjuntamente, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de aseguramiento de la calidad (QA) y las pruebas se guardan en una sola rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Fusionaste personalmente la solicitud de incorporación de cambios (PR) de la valoración con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la función, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de QA en varias PR. Para simplificar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y rama, y todo ese trabajo se incluirá en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionarás el cambio completo de la función y la evidencia de comprobación.
- crearás la PR de filtrado.
- habilitarás Agent Merge solo después de la revisión y confirmarás que la PR se ha fusionado.

## Escenario

A lo largo del flujo de filtrado, has utilizado Copilot para planificar, implementar y comprobar una función. Tailspin Toys ahora quiere automatizar el trabajo restante de la PR manteniendo bajo el control del desarrollador la autorización de la fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Al habilitarlo, Copilot se ocupa de los bloqueos de la PR: corrige las comprobaciones fallidas de integración continua (CI), responde a comentarios de revisión y vuelve a basar la rama cuando sea necesario; después habilita la fusión automática de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Utiliza Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo conjuntamente, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya terminado correctamente, realizará la fusión.
7. Comprueba que ves un mensaje de Copilot parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no elude aprobaciones obligatorias, protecciones de rama, colas de fusión, configuración del repositorio ni permisos faltantes. Si se bloquea, lee el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, la ejecución de pruebas y la comprobación del código, así como el proceso de solicitudes de incorporación de cambios. Tú:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- has inspeccionado el cambio completo de la función y la evidencia de comprobación.
- has creado la PR de filtrado.
- has habilitado Agent Merge solo después de la revisión y has confirmado que la PR se ha fusionado.

A continuación, [explorarás otros comandos rápidos útiles de Copilot CLI][next-lesson] para contexto, modelos, compartición y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
