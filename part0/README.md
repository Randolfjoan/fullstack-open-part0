# Parte 0 - Ejercicios 0.4, 0.5 y 0.6

Ejercicios 0.1 (HTML), 0.2 (CSS) y 0.3 (formularios HTML) son de lectura:
el propio material dice que *no se envian a GitHub*.

Los tres diagramas pedidos estan como Markdown con sintaxis Mermaid
(los renderiza GitHub directamente en la vista del fichero):

| Ejercicio | Fichero |
|---|---|
| 0.4 - Nueva nota (diagrama de la version tradicional) | `exercise-0.4-nueva-nota.md` |
| 0.5 - Diagrama de la version de una sola pagina (SPA) | `exercise-0.5-diagrama-spa.md` |
| 0.6 - Nueva nota en la version de una sola pagina | `exercise-0.6-nueva-nota-spa.md` |

## Que distingue 0.5 de 0.4

En 0.4 el **servidor genera el HTML** de las notas y el navegador solo lo
recibe (aplicacion web tradicional). En 0.5 el servidor devuelve el documento
vacio y el **navegador** pide `data.json` y renderiza el DOM: la pagina no se
recarga nunca. El 0.6 es el 0.4 aplicado a la SPA: el POST ocurre igual, pero
la respuesta se aplica al DOM sin recargar.

## Envio

Los ejercicios se envian **una parte a la vez** y se marcan como realizados en
el sistema de envio de ejercicios del curso:
https://studies.cs.helsinki.fi/stats/courses/fullstackopen
