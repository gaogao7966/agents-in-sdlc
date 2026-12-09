---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta o hay información de contexto que Copilot debe conocer, debes asegurarte de que ese contexto esté accesible. Una de las formas principales de compartir contexto específico es mediante [archivos de instrucciones][instruction-files], que indican cómo debe generarse el código.

En este ejercicio:

- explorarás cómo el contexto del proyecto, las directrices de código y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta;
- generarás la primera porción de datos para el filtrado, un ayudante de editores, con las instrucciones actuales;
- añadirás un nuevo estándar global del repositorio a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma indicación y observarás cómo el código generado adopta el nuevo estándar;
- confirmarás la actualización de instrucciones y la porción de filtrado en `main`.

> [!CAUTION]
> El código generado puede diferir de algunos estándares establecidos. Copilot no es determinista. El objetivo es observar la tendencia de cambio después de actualizar las instrucciones, no obtener una salida idéntica carácter a carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La UI debe tener un aspecto moderno y modo oscuro.
- La documentación debe añadirse al código mediante comentarios TSDoc.
- Cada archivo debe incluir al comienzo un bloque de comentarios que describa su propósito.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para seguir las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de código y tus requisitos. Puedes especificar convenciones de código, bibliotecas y tipos de comentarios preferidos. Puedes crear instrucciones para todo el repositorio o para tipos concretos de archivo.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud del repositorio. Debe contener información global relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, archivos que proporcionan directrices para tareas o tipos de archivo concretos.

> [!NOTE]
> Al trabajar en el IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para las sugerencias de autocompletado o edición siguiente.
>
> Copilot Chat, Copilot CLI y el agente nube de Copilot utilizan tanto el archivo global como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Además, Copilot admite formatos alternativos como [AGENTS.md y CLAUDE.md][custom-instructions-support].

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén `copilot-instructions.md` centrado en orientación global del proyecto.
- Utiliza `*.instructions.md` para tareas o tipos de archivo específicos.
- Usa lenguaje natural, ejemplos claros y evita instrucciones ambiguas.
- Los archivos no tienen una estructura única: experimenta para encontrar lo que mejor funciona en tu proyecto.

> [!TIP]
> Explora [awesome-copilot][awesome-copilot] para encontrar plantillas y ejemplos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones de este proyecto

Lee los archivos de instrucciones que incluye el repositorio:

1. Abre `.github/copilot-instructions.md`.
2. Observa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y revisa las instrucciones de Astro, Drizzle, pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que determina qué archivos reciben estas instrucciones.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos e instrucciones existentes.

> [!NOTE]
> La sección **Code formatting requirements** define los estándares de formato del proyecto, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Crear una rama para los cambios

1. Vuelve al Codespace del ejercicio anterior.
2. Abre un terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utilizar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de empezar, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

1. Cierra las pestañas abiertas de ejercicios anteriores.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el menú de agentes de Copilot Chat.

   ![Captura del selector de modo de Copilot Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía esta indicación:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica cambios al ayudante y sus pruebas.
6. Observa que el ayudante propuesto utiliza un cliente `db` como primer argumento y devuelve una matriz tipada, siguiendo las convenciones de la capa de datos.
7. También observarás que el código no incluye comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, puede añadir comentarios incluso sin haberle indicado explícitamente que lo haga. En ese caso, el objetivo sigue siendo comprobar que mejora la coherencia después de actualizar las instrucciones.

## Añadir un nuevo estándar al repositorio

1. Reabre `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**, cerca de la línea 27.
3. Añade inmediatamente debajo las siguientes líneas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Volver a ejecutar la indicación y observar el cambio

1. En Copilot Chat, selecciona **New Chat** para limpiar el contexto.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma indicación:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. El archivo debería comenzar con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. La función debería incluir un comentario TSDoc parecido a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Has orientado a Copilot para que siga un estándar nuevo del proyecto y lo aplique al código que utilizará el siguiente ejercicio.

## Confirmar las instrucciones y subir la rama

Las instrucciones son activos del repositorio y se gestionan como cualquier otro cambio.

1. Abre un terminal nuevo con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Revisa los cambios de las instrucciones y del ayudante.
3. Confirma y sube la rama:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add documentation standards and publishers helper"
   git push -u origin custom-instructions
   ```

4. Fusiona la rama en `main`. Instrucciones y código se aplicarán a partir de ahí.

## Resumen y siguientes pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has aplicado un estándar nuevo. A continuación, [probarás el modo agente][next-lesson] para implementar el resto del filtrado.

## Recursos

- [Añadir instrucciones personalizadas para Copilot][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
