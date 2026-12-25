# La biblioteca por dentro

## Cómo funciona

1. Cada libro se corta en **fragmentos** de unos párrafos (1,600 letras, con 200 repetidas para no partir una idea).
2. Un modelo convierte cada fragmento en **768 números**: la huella de su significado. Lo parecido queda cerca aunque use otras palabras.
3. Las huellas se guardan en Qdrant, una base de datos, junto con libro, página y número de fragmento.
4. La pregunta también se vuelve números y se traen los fragmentos más cercanos.

A eso se le llama RAG: antes de contestar, la IA recibe las páginas que importan. Buscando así, a secas, **siempre gana el mismo libro**. Por eso:

| Regla | De fábrica | Campo en `~/.oraculo/config.json` |
|---|---|---|
| Fragmentos por libro, máximo | 2 | `max_por_libro` |
| Fragmentos por tradición, máximo | 3 | `max_por_tradicion` |
| Periferia fértil: lo que tocó la pregunta desde otra puerta | 25 % | `periferia` (0 a 0.5) |

Si la biblioteca tiene pocas tradiciones, puede devolver menos resultados que los pedidos: es la regla trabajando. Sube `max_por_tradicion` si estorba.
Bitácoras y sueños pesan un poco menos que los libros, para que la persona no se lea sólo a sí misma.

## Instalar

Todo va en una carpeta aparte, `~/.oraculo/programa`; para desinstalar basta borrarla. Hace falta Python 3.10 o más nuevo.

**Linux** (la primera línea de `pip` evita bajar varios GB de controladores de tarjeta gráfica):

    python3 -m venv ~/.oraculo/programa
    ~/.oraculo/programa/bin/python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
    ~/.oraculo/programa/bin/python -m pip install -r O/requirements.txt

**Mac** (con chip Apple; en Mac Intel puede no haber versión reciente de `torch`, revísalo antes):

    python3 -m venv ~/.oraculo/programa
    ~/.oraculo/programa/bin/python -m pip install -r O/requirements.txt

**Windows** (PowerShell):

    py -m venv "$HOME\.oraculo\programa"
    & "$HOME\.oraculo\programa\Scripts\python.exe" -m pip install -r O\requirements.txt

Desde aquí, corre siempre `oraculo.py` con ese Python. La primera vez baja el modelo `intfloat/multilingual-e5-base` (1.1 GB); después trabaja sin internet.

    … oraculo.py indexar --ensayo     # cuenta y avisa
    … oraculo.py indexar              # arma; si se corta, retoma
    … oraculo.py estado

## Biblioteca grande

De fábrica Qdrant vive en una carpeta, sin instalar nada más. Es para **hasta unos 20,000 fragmentos** (de 50 a 100 libros). Más allá, usa el servidor,
que necesita Docker (o Podman, con las mismas opciones):

    docker run -d --name oraculo-qdrant --restart unless-stopped \
      -p 127.0.0.1:6333:6333 -v oraculo_qdrant:/qdrant/storage qdrant/qdrant

No quites `127.0.0.1`: sin eso, cualquiera en la misma red podría leer la biblioteca. Luego cambia `"qdrant": "local"` por
`"qdrant": "http://127.0.0.1:6333"` en la configuración y vuelve a indexar; se arma de nuevo desde los libros. La de 690 libros del video tiene
unos 273 mil fragmentos y corre en una computadora vieja sin tarjeta gráfica, pero armarla toma días: hazlo por partes.

## Cada noche

Programa `oraculo.py indexar` a una hora en que la computadora esté prendida. Sólo procesa lo nuevo. Pide permiso antes de crear la tarea.

- **Linux:** `crontab -e` → `0 3 * * * $HOME/.oraculo/programa/bin/python RUTA/scripts/oraculo.py indexar >> $HOME/.oraculo/noche.log 2>&1`
- **Mac:** un agente de `launchd` con el mismo comando. La Mac dormida lo corre al despertar.
- **Windows:** Programador de tareas, diario, con el `python.exe` de `programa` y el argumento `RUTA\scripts\oraculo.py indexar`.

Si los libros o sueños viven en una nube, usa su aplicación de escritorio y marca la carpeta como **disponible sin conexión**.

## Cuando algo falla

| Qué pasa | Qué hacer |
|---|---|
| «sin texto (¿escaneado?)» | El PDF son fotos de páginas. Pásalo por OCR, por ejemplo `ocrmypdf -l spa entrada.pdf salida.pdf`, y guarda el resultado como archivo nuevo |
| «La biblioteca está ocupada» | Está indexando en otra ventana. Espera, o pasa al servidor, que sí atiende a varios |
| Siempre salen los mismos libros | Usa `--lente`, baja `max_por_libro` a 1 o agrega tradiciones |
| Salen cosas que no vienen al caso | Pregunta con una frase completa, no con una palabra; baja `periferia` a 0.1 |
| Un libro quitado sigue saliendo | `indexar --limpiar`. Antes confirma que el disco de los libros está conectado |
| Letras revueltas en un PDF | El archivo está mal hecho. Busca otra edición o EPUB |
| Se queda sin memoria | Cierra programas y vuelve a correr `indexar`: retoma donde iba |

**Respaldo:** lo valioso son los libros, bitácoras, sueños, `config.json` y `mi-oraculo.md`. La biblioteca se puede volver a armar.
**Borrar todo:** elimina `~/.oraculo` (y el contenedor, si lo creaste). Los libros no se tocan.
