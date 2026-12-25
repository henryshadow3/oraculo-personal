# El asistente: de cero a un oráculo que contesta

Una pregunta a la vez. Si contesta varias juntas, no las repitas. Si dice «lo que tú recomiendes», usa la recomendada y sigue.
Si ya hay configuración, muestra lo que hay y pregunta sólo lo que quiere cambiar.

## Etapa 1 · Qué le conviene

Pregunta: **«¿Qué quieres tener al terminar hoy?»**

| Opción | Qué es | Qué necesita |
|---|---|---|
| **A. Sólo cambiarle los lentes a mi IA** | Los cinco renglones, más sus respuestas de la etapa 2 | Un celular, 5 minutos |
| **B. Que conteste desde algunos libros** | Un proyecto o cuaderno con sus archivos en la aplicación que ya usa | Una cuenta; hay límite de archivos |
| **C. Mi biblioteca completa en mi computadora** (recomendada si `alcanza: true`) | Esta skill entera | 4 GB de memoria, 5 GB libres, Python 3.10 o más |

Si `revisar` dice `alcanza: false`, explica qué falta y ofrece A o B. No insistas con C.

### Sin computadora (A y B)

Haz las preguntas 1, 3, 5, 6, 7, 8 y 9 de la etapa 2. Entrega un solo texto listo para copiar en las instrucciones personalizadas:
los [cinco renglones](../assets/cinco-renglones.txt) ajustados a sus respuestas. En B, agrega: «contesta desde los archivos de este
proyecto y cita el archivo y la página». Aclara que **sin sus libros adentro, la IA saca las fuentes de su memoria y puede equivocarse**.

## Etapa 2 · La entrevista

| # | Pregunta | Opciones (la primera es la recomendada) | Campo |
|---|---|---|---|
| 1 | ¿Cómo quieres que te llame? | libre | `nombre` |
| 2 | ¿Cómo se va a llamar tu oráculo? | libre | `nombre_oraculo` |
| 3 | ¿Para qué lo quieres? | sueños · estudio · decisiones · oración · otra | `busca` |
| 4 | ¿Dónde están tus libros? | crear `~/Oraculo/Libros` · ya tengo una carpeta · todavía no tengo | `carpeta_libros` |
| 5 | ¿Qué tradiciones te importan? | proponer las subcarpetas que encuentres | `tradiciones` (lista) |
| 6 | ¿Alguna es tu casa, la que habla primero? | ninguna, que la elija la pregunta · cuál | `tradicion_de_casa` |
| 7 | ¿Qué lugar le das a la ciencia? | manda en lo material y no juzga lo espiritual: `material` · que dialogue: `dialogo` · `sin_preferencia` | `lugar_ciencia` |
| 8 | ¿Cómo quieres que lea tus sueños? | primero mis palabras exactas: `palabras` · desde mis libros: `tradicion` · `ambas` | `lectura_suenos` |
| 9 | ¿Cómo debe cerrar una lectura? | una acción pequeña: `acto` · cuatro preguntas Yod-He-Vav-He: `yhvh` · mi método: `propio` (y `metodo_propio`) · `ninguno` | `metodo` |
| 10 | ¿Quieres guardar bitácora de las sesiones? | sí, en `~/Oraculo/Bitacoras` · ya tengo carpeta · no | `carpeta_bitacoras` |
| 11 | ¿Y tus sueños? | sí, en `~/Oraculo/Suenos` · ya tengo carpeta · no | `carpeta_suenos` |

Antes de la 10, di esto con tus palabras: *«La biblioteca se arma y se busca en tu computadora. Pero cuando yo te contesto, los
pasajes que leo y lo que me cuentas pasan por el servicio de IA que estés usando. Si algo no debe salir de tu máquina, no me lo
dictes y no lo pongas en estas carpetas.»*

Repite el resumen en cinco líneas y pregunta si está bien. Crea las carpetas que haya aceptado. Escribe las respuestas en un JSON
como [este ejemplo](../assets/respuestas-ejemplo.json) y guárdalas:

    python3 O/scripts/oraculo.py configurar --respuestas respuestas.json

Si hay errores no guarda nada y dice qué corregir. Quien prefiera la terminal puede correr `configurar` sin más: hace estas mismas preguntas.

## Etapa 3 · Los libros

- **Una subcarpeta por tradición.** El nombre de la carpeta es el nombre de la tradición, y sirve para que ninguna acapare las respuestas.
- Lee PDF con texto, EPUB, Word (`.docx`), `.md` y `.txt`. EPUB y Word no traen páginas: cita sección o fragmento.
- Si no tiene libros: que empiece con **tres a cinco** que ya conozca. Hay obras de dominio público en Proyecto Gutenberg, Wikisource y la
  Biblioteca Virtual Miguel de Cervantes. No busques copias pirata.
- No ordenes ni muevas sus archivos sin permiso. Propón el orden y espera su sí.

## Etapa 4 · Instalar y armar

1. Pide permiso: *«Voy a instalar cuatro programas libres en una carpeta aparte y a bajar una sola vez un modelo de lectura. Son unos 3 GB
   en total»*. Los pasos por sistema están en [rag](rag.md#instalar).
2. `indexar --ensayo`: cuenta fragmentos y avisa qué libros no se pueden leer. No baja ni guarda nada.
3. Da el tiempo antes de empezar: en una laptop de 2017 sin tarjeta gráfica, **unos 80 fragmentos por minuto**. Un libro mediano son 200 a
   400, o sea de 3 a 5 minutos. Si pasa de 20,000 fragmentos, ve antes a «Biblioteca grande» en [rag](rag.md#biblioteca-grande).
4. Empieza con un solo libro o tradición para que vea el resultado hoy. Lo demás puede correr en la noche: si se interrumpe, retoma.

## Etapa 5 · La primera pregunta

Pide una pregunta o un sueño reales. Haz la búsqueda, contesta como dice «Modo oráculo» y **enséñale la cita para que abra el libro y la compruebe**.
Después pregunta: **«¿Qué le cambiarías a cómo te contesté?»** y ajusta `mi-oraculo.md` o la configuración.

## Etapa 6 · Sólo si lo quiere

Ofrece una por una; ninguna es necesaria:

- **Que se actualice sola cada noche** → [rag](rag.md#cada-noche).
- **Hablarle desde el celular** → usar el control remoto del agente que tenga, si lo ofrece. Consulta su documentación actual; no abras puertos
  del módem ni publiques la biblioteca en internet.
- **Dictar los sueños** → dictado del teléfono, sin corregir → [bitácoras](bitacoras.md).

Cierra con tres líneas: qué quedó, dónde está y cómo se le pregunta.
