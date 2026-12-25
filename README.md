# Oráculo personal

Una skill para que tu IA te conteste **desde tus libros**, con libro y página. La hizo Enrique Sombra para el video
«Así uso la IA en mi camino espiritual».

## Cómo se usa

**1. Descárgala:** [bajar el ZIP](https://github.com/henryshadow3/oraculo-personal/archive/refs/heads/main.zip) y descomprímelo.

**2. Con un agente que trabaja en tu computadora** (Claude Code u otro parecido), abre esa carpeta y dile:

> Lee el archivo SKILL.md de esta carpeta y ayúdame a crear mi oráculo.

Te va a hacer unas once preguntas, una por una, y arma lo demás contigo. Si usas Claude Code y quieres dejarla instalada:

    git clone https://github.com/henryshadow3/oraculo-personal ~/.claude/skills/oraculo-personal

**Sólo con el celular:** copia los cinco renglones de `assets/cinco-renglones.txt` en las instrucciones personalizadas de tu IA.

**Sin agente:** sigue `references/rag.md` y corre `scripts/oraculo.py configurar`; el programa te hace las mismas preguntas.

## Lo que conviene saber

- Los libros los pones tú. Aquí no viene ninguno.
- La biblioteca vive en tu computadora. Lo que platicas, y los pasajes que la IA lee para contestarte, sí pasan por el servicio de IA que uses.
- El programa lee tus archivos, pero no los cambia ni los borra.
- No sustituye a tu médico, a tu terapeuta ni a tu maestro. La IA trae la biblioteca; el acto es tuyo.

## Estado

Probada en Linux. En Mac y Windows debería funcionar, pero todavía no se ha probado: si algo falla, abre un *issue* y cuéntalo,
sin pegar textos privados.

## Licencia

[MIT](LICENSE): puedes usarla, cambiarla y compartirla, conservando el crédito a Enrique Sombra.
