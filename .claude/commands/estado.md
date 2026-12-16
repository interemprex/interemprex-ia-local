---
description: Cerrar la tarea actual añadiendo su entrada a ESTADO_PROYECTO.md
argument-hint: "[título corto de lo hecho]"
---

# Cerrar tarea en ESTADO_PROYECTO.md

Cierra la tarea de esta sesión dejándola escrita en `ESTADO_PROYECTO.md`, con el
formato que exige `AGENTS.md`. Título propuesto por el usuario: **$ARGUMENTS**
(si viene vacío, deduce uno corto de lo hecho en la sesión).

## Antes de escribir

1. Lee `AGENTS.md` y `CLAUDE.md` si aún no los tienes en contexto.
2. Lee el final de `ESTADO_PROYECTO.md` para seguir el estilo de las entradas
   anteriores y para no repetir lo que ya está dicho.
3. Reúne los hechos de **esta** sesión: qué archivos cambiaron, qué comprobaciones
   se ejecutaron y con qué resultado literal, qué falló, qué quedó a medias.

## Qué añadir

Una sección nueva al final del archivo, con este encabezado:

```
## <Título> — <día de mes de año, en letra> — <asistente> en <equipo>
```

El equipo es **F**, **Mac** o **D**: la regla de `CLAUDE.md` es confirmar siempre
en qué máquina se ejecutó cada comando, y no confundir el localhost de D con el
de F. Si una orden se ejecutó en un sitio y otra en otro, dilo por separado.

Dentro, con subapartados `###` según haga falta:

- **Qué se ha hecho**, en hechos, no en intenciones.
- **Archivos tocados**, por su nombre.
- **Comprobaciones ejecutadas**: la orden exacta y su salida real. Una tabla
  «Comprobación / Resultado» va bien cuando son varias.
- **Qué falló o no se pudo comprobar**, si aplica.
- **Limitaciones** de lo entregado.
- **Siguiente paso, no iniciado.**
- **Commit**, cuando exista: el hash completo y el corto, y si está publicado.

## Reglas que no se saltan

- **Solo hechos verificados.** No escribas que algo funciona si no lo has
  ejecutado en esta sesión y visto su salida. Una propuesta no es una acción
  terminada: márcala como propuesta.
- **Si no puedes escribir el archivo**, entrega el texto de la entrada en la
  respuesta y di claramente que no se ha guardado.
- **No reescribas ni borres entradas anteriores**, ni siquiera para corregirlas:
  si algo antiguo quedó superado, dilo en la entrada nueva y marca la anterior
  como superada donde esté, sin reinterpretar el trabajo de otro asistente.
- **Un solo asistente edita el árbol a la vez.** Si ves cambios sin explicar que
  no son tuyos, para y pregunta antes de escribir.

## Al terminar

Di en una línea qué se ha añadido y cuál es el siguiente paso propuesto. Si hay
cambios sin publicar en GitHub, dilo explícitamente: el archivo distingue entre
lo hecho y lo publicado.
