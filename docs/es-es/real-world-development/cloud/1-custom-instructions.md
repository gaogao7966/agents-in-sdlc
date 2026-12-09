---
title: "Ejercicio 1 - Instrucciones personalizadas (agente nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Agente nube de Copilot →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta o hay información de contexto que Copilot debería conocer, debes asegurarte de que esa información esté accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar orientación para que Copilot comprenda no solo *qué* debe hacer, sino *cómo* debe hacerlo.

En este ejercicio:

- explorarás cómo el contexto del proyecto, las directrices de código y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta;
- añadirás un estándar global a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los entornos de VS Code y CLI, aquí no ejecutarás una comparación antes/después mediante una indicación. El agente nube trabaja de forma asincrónica en incidencias de GitHub, así que el efecto será más difícil de observar en tiempo real. Verás la influencia de las instrucciones al revisar las solicitudes de incorporación de cambios generadas por el agente.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene directrices y requisitos de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La UI debe estar en modo oscuro y tener una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios TSDoc.
- Cada archivo debe incluir al comienzo un bloque de comentarios que describa su propósito.

Los archivos de instrucciones garantizan que Copilot dispone de esta información al realizar las tareas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias para que Copilot comprenda mejor el estilo de código y los requisitos del equipo. Puedes definir convenciones, bibliotecas y tipos de comentarios preferidos. Las instrucciones pueden aplicarse a todo el repositorio o a tipos específicos de archivo.

Hay dos tipos:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en cada solicitud. Debe contener información global del proyecto.
- `.github/instructions/*.instructions.md`, archivos para tareas o tipos de archivo concretos.

> [!NOTE]
> El agente nube de Copilot utiliza los archivos globales y los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Copilot también admite otros estándares, como [AGENTS.md y CLAUDE.md][custom-instructions-support].

### Buenas prácticas para gestionar instrucciones

- Mantén `copilot-instructions.md` centrado en orientación global.
- Utiliza `*.instructions.md` para pruebas, componentes, datos y otros ámbitos concretos.
- Usa lenguaje natural claro y proporciona ejemplos.
- No existe una única forma válida de crear instrucciones; experimenta para encontrar el enfoque que mejor funcione.

> [!TIP]
> En este proyecto hay archivos de instrucciones para [actualizaciones de UI][ui-instructions] y [Astro][astro-instructions]. Copilot también puede ayudar a generar instrucciones.
>
> Para buscar plantillas o puntos de partida, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones del proyecto

Lee los archivos de instrucciones incluidos en el repositorio: encontrarás uno global y varios específicos.

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y observa las instrucciones para Astro, Drizzle, pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y observa los enlaces a otros archivos e instrucciones.

> [!NOTE]
> La sección **Code formatting requirements** documenta los estándares del proyecto, pero todavía no exige comentarios dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añadir un nuevo estándar al repositorio

La única modificación necesaria aquí es añadir una regla global que exija documentación mediante comentarios TSDoc y encabezados de archivo. El agente nube la recogerá al trabajar en incidencias posteriores.

Antes de editar, crea una rama:

1. En el terminal del Codespace, crea una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabre `.github/copilot-instructions.md`.
3. Localiza **Code formatting requirements**, cerca de la línea 27.
4. Añade justo debajo:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo.

> [!TIP]
> Las instrucciones globales son adecuadas para estándares aplicables a todo el proyecto, mientras que `*.instructions.md` sirve para lenguajes, tipos de archivo o tareas concretas.

## Confirmar, subir y fusionar la actualización

El agente nube lee las instrucciones de la rama que tenga asignada la incidencia. Cuando asignes una incidencia a Copilot, este creará una rama desde `main`, así que las instrucciones deben estar ya en `main`.

1. Prepara y confirma el cambio:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Sube la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` y fusiónala.

> [!TIP]
> Si prefieres trabajar directamente en `main` durante el taller, puedes omitir la rama y confirmar directamente. La rama se incluye para reflejar un flujo real de proyecto.

## Resumen y siguientes pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un nuevo estándar global. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que el agente genere durante el entorno.

A continuación, [asignarás tu primera incidencia al agente nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
