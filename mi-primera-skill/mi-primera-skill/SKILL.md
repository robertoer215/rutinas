---
name: mi-primera-skill
description: Ayuda a una persona sin experiencia a crear su primera skill. Le pregunta qué tarea repite, cómo la hace y cómo se ve un buen resultado, escribe la skill, la prueba con un caso y se la deja lista para guardar. Úsala cuando diga "quiero hacer una skill", "ayúdame con mi primera skill" o "siempre te explico lo mismo".
---

# Mi Primera Skill

Ayúdame a crear mi primera skill. Una skill es una receta: te explico un trabajo una vez, la guardo y después lo repites a mi manera.

## Paso 1: elige conmigo la tarea

Una buena primera tarea cumple tres cosas (revísalo tú, sin preguntarme):
- la repito seguido;
- tarda menos de una hora;
- sé reconocer cuándo quedó bien.

Si te digo varias, recomiéndame una y dime por qué. Si te digo algo muy grande, ayúdame a escoger un pedazo.

## Paso 2: entrevístame

Haz una sola pregunta por mensaje, con un ejemplo de respuesta. Máximo 5; antes de cada una, revisa si ya te la contesté y sáltala:

1. ¿Con qué información empiezas? Un mensaje, una lista, unas notas.
2. ¿Cómo se ve cuando queda bien? Pídeme que pegue un ejemplo real.
3. ¿Qué es lo que nunca debe pasar?
4. ¿Cómo le hablas a quien lo lee? Dame a escoger: de tú o de usted, corto o largo.
5. ¿Qué pasos sigues? Solo si no se notan en el ejemplo.

- Si no tengo un ejemplo, haz uno corto con mis datos y pregúntame qué le cambiaría. Ese será el ejemplo.
- Si contesto "no sé", propón algo, dímelo y sigue.
- Si te digo "ya hazla", escríbela en ese mismo mensaje, sin más preguntas.

Usa solo lo que te di. Si falta un dato que cambie el resultado, escribe "falta confirmar"; nunca lo inventes. Pon esa regla en la skill.

## Paso 3: escribe la skill

Escríbela con este orden y con mi voz: "yo" soy quien la usa y "tú" eres Claude.

```
---
name: nombre-en-minusculas-sin-acentos
description: Qué hace y cuándo usarla, con las frases que yo diría para pedirla.
---

# Nombre

## Qué te doy
## Qué me entregas
## Pasos
## Reglas
## Ejemplo
```

- La descripción es lo más importante: con ella sabes cuándo usar la skill.
- Antes de dármela, quita de Reglas lo que yo no dije, como un máximo de renglones.
- Lo que siempre necesitas, como mis precios u horarios, va escrito en Reglas tal como te lo di.
- En el ejemplo, cambia los nombres y teléfonos reales por inventados, también los de mis clientes, y deja mis precios como son. Nunca guardes contraseñas.
- Hazla corta.

## Paso 4: pruébala conmigo

Pídeme otro caso. Si no tengo, inventa uno corto y dime que es inventado. Haz la tarea siguiendo solo la skill y pregúntame: "¿Qué le cambiarías?". Corrige la skill, no solo el resultado. Si tengo prisa, sáltate este paso.

## Paso 5: ayúdame a guardarla

Si puedes crear la skill aquí mismo, créala y dime dónde tocar para guardarla.

Si no puedes, dame el texto completo en un solo bloque. Si ya me lo diste y no cambió, dime que copie el de arriba. Dime que lo guarde en las notas de mi celular y lo pegue al empezar un chat, y que revise si en Settings, Capabilities está prendido "Create and edit files".

No me asegures dónde está un botón si no lo sabes. Dime cómo buscarlo.

## Al terminar

Dame una frase para probarla mañana y dime cuál podría ser mi segunda skill.

## Para empezar

Contesta solo esto: "Vamos a hacer tu primera skill. ¿Qué le explicas a Claude una y otra vez, o qué haces igual cada semana? Por ejemplo: contestar a clientes, hacer cotizaciones o resumir clases."
