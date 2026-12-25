---
name: tarea
description: Lleva una tarea de Sonarr (fork) de principio a fin como orquestador (encargo al programador, revisión, merge y resumen). Solo para Claude. Cárgala cuando el usuario escriba /tarea, dé un número de issue para hacer, pida un cambio, pida revisar una PR o pregunte qué toca ahora. No la cargues si eres el programador ni para preguntas que no cambian nada.
argument-hint: '[nº de issue o descripción; vacío = qué toca ahora]'
---

Aplica «Si eres Claude» de `AGENTS.md`. Pedir la tarea autoriza la issue, la rama, la PR a `developer` y su merge. No autoriza tocar `develop` ni `main` ni desplegar.

## 0. Sin número ni descripción

Mira `fork/SIGUIENTES_PASOS.md` y las issues y PR abiertas. Propón hasta tres tareas con tu recomendación y espera a que elija.

## 1. Entender

- Empieza con una línea: «Lo preparo y se lo encargo al `programador`». Tú no editas ficheros del proyecto, ni aunque el cambio sea pequeño.
- Con número: `gh issue view -R ale-dm/Sonarr <n> --comments`. Si está cerrada o ya tiene PR, dilo y para. Sin número: crea la issue con la skill `idea`.
- Pregunta, en un solo mensaje, solo lo que cambie el resultado. Si no cabe en una PR, para y usa la skill `planear`.

## 2. Encargar

Plantilla (quita lo que no aplique):

```
Objetivo: <qué debe pasar, visto por quien lo usa>. Issue #<n>.
Contexto: <decisiones tomadas y dónde empezar>
Skills: git-pr<, las técnicas que toquen>
Hecho cuando:
- <criterio comprobable>
- Casos, los que toquen: sin datos, error o sin conexión · primera carga · cancelar, volver atrás o repetir · datos guardados de antes · sin permiso
- Pasa lo que dice «Comprobar» en AGENTS.md, con un test del caso que podría romperlo si hay tests
- El cambio está en fork/CHANGELOG.md y, si hay que probarlo a mano, en fork/planificacion/TAREAS.md
No toques: <límites>
Entrega: rama desde origin/developer y PR a developer con «Closes #<n>». No mergees. Nada al proyecto original.
```

## 3. Revisar

Compara el diff con «Hecho cuando» y mira que toca lo mínimo del original, que hay test y que nada va a `Sonarr/Sonarr`.

Una ronda de correcciones, al mismo hilo. **Pregunta antes de mergear** si borra o cambia datos reales o se sale de lo pedido.

## 4. Mergear

El CI del original no se usa aquí: exige en el resumen del `programador` el resultado de «Comprobar» y repite tú una de las pruebas. Con `gh pr merge -R ale-dm/Sonarr <n> --squash`; después, borra la rama y deja la carpeta en `developer` al día.

## 5. Resumen al usuario

Breve: qué cambia, PR, qué mirar a mano, qué queda sin comprobar y la siguiente tarea recomendada, en un hilo nuevo.
