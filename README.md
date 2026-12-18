# Cyber Xiaoya Live · Avatar digital por componentes (Vidu s2)

> 🍎 **Usuarios de Mac / Apple Silicon**: consulten la [guía de inicio para macOS](README-MAC.md).
> La adaptación para macOS fue aportada por la comunidad, por [@innocent123](https://github.com/innocent123), y probada en un M4 Pro / 24 GB. ¡Gracias por la contribución! Véanse los [PR #4](https://github.com/cyber-xiaoya/cyber-xiaoya-live/pull/4) y [PR #7](https://github.com/cyber-xiaoya/cyber-xiaoya-live/pull/7).

> **Este proyecto es gratuito y de código abierto para siempre.** Única fuente oficial: https://github.com/cyber-xiaoya/cyber-xiaoya-live
> No está autorizada ninguna venta, descarga o instalación de pago. Puedes denunciarla mediante un [Issue](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues) o mencionándome en el grupo oficial del proyecto.

> 👤 **Autor: 天工开帧** · [Douyin](https://v.douyin.com/BgCJXnllitM/) · [Bilibili](https://space.bilibili.com/11946287) · [YouTube](https://www.youtube.com/@jintaoyi) · [Blog](https://www.19980303.xyz/)

> 📦 **Repositorio complementario**: [Cyber Xiaoya · Recolector de comentarios en directo](https://github.com/cyber-xiaoya/cyber-xiaoya-danmaku) — Douyin / Bilibili / YouTube / WeChat Channels. Instálalo y configura `tts.output` como `dh` para enviar los comentarios de los espectadores al puente de este repositorio.

> ⚠️ **Importante: esto no es una aplicación terminada que se pueda ejecutar con una descarga y un doble clic.**
> Este repositorio contiene el **software completo** (escenario web + puente local + flujo completo de comentarios/lista de reproducción/descargas),
> pero **no incluye** la apariencia del autor, su voz clonada, personalidad, biblioteca de acciones, canciones ni claves de API: tendrás que prepararlos.
> Este README explica todos los pasos necesarios para empezar desde cero; calcula aproximadamente **1 hora**.

> 🍎 **Usuarios de macOS (Apple Silicon)**: consulten [README-MAC.md](README-MAC.md). También se puede usar sin GPU NVIDIA:
> la voz se genera mediante `say` / `edge-tts` / OmniVoice local con MLX (compatible con clonación), mientras que Vidu renderiza el avatar en la nube.

## Stack utilizado

- **Interfaz:** HTML, CSS y JavaScript en una página local del escenario.
- **Servidor local:** Python 3.12, FastAPI y Uvicorn; HTTP, WebSocket y puente con Vidu.
- **IA conversacional:** API compatible con OpenAI (DeepSeek como opción predeterminada).
- **Síntesis de voz (TTS):** OmniVoice en WSL2 con CUDA como configuración principal; en la rama de macOS también están disponibles `say`, `edge-tts`, `siliconflow` y `mlx`.
- **Avatar y transmisión en directo:** Vidu Cloud API y WebRTC/RTC.
- **Dependencias Python principales:** `httpx`, `websockets`, `python-multipart`, `numpy`, `gradio_client`, `edge-tts` y `certifi` (véase `requirements.txt`).
- **Entorno y utilidades:** Windows 10/11, PowerShell, WSL2/Ubuntu y ffmpeg; Python y `uv` para gestionar el entorno.

---

## Resultado

<p align="center">
  <img src="assets/live-on-douyin.jpg" width="620" alt="Cyber Xiaoya durante una transmisión en directo de Douyin">
</p>

Captura **real de una transmisión de Douyin en un teléfono**: llega el comentario de un espectador → el escenario traduce la instrucción en una acción → el avatar la ejecuta (en la imagen, «saca unas gafas de sol y póntelas»).
Abajo aparece lo que está diciendo (generado por un LLM y sintetizado localmente mediante TTS).

<p align="center">
  <img src="assets/demo.gif" width="320" alt="Demostración de 6 segundos: los comentarios controlan las acciones del avatar">
</p>

> Grabación real de 6 segundos. Se ve cómo un comentario se convierte en una instrucción y el avatar la ejecuta.
> 🎬 [**Vídeo original con sonido** (720×1560, adjunto de v1.0.0)](https://github.com/cyber-xiaoya/cyber-xiaoya-live/releases/download/v1.0.0/demo-sound.mp4) · Versión sin sonido [demo.mp4](assets/demo.mp4)

<p align="center">
  <img src="assets/stage-panel.png" width="820" alt="Escenario (panel del streamer)">
</p>

Este es el **«escenario» que ve el streamer**: a la izquierda, el avatar y los subtítulos en tiempo real; a la derecha, instrucciones rápidas, peticiones de canciones e imágenes de referencia.
En la fila inferior están las opciones para escribir, enviar acciones directamente, pedir canciones, interrumpir y configurar. (Ejemplo de interfaz; los subtítulos son datos de demostración).

## 0. Qué necesitas

| Elemento | ¿Obligatorio? | Descripción |
|---|---|---|
| Windows 10/11 + GPU NVIDIA (≥8 GB de VRAM) | Sí | El renderizado se realiza en la nube, pero el TTS se ejecuta localmente |
| Cuenta y API Key de Vidu | Sí | Renderizado y transmisión del avatar; se cobra por segundo (1 crédito/segundo) |
| API Key de LLM (DeepSeek o cualquier API compatible con OpenAI) | Sí | «El cerebro» del avatar |
| Servicio TTS (OmniVoice / véase §2.4) | Sí, si quieres que hable | Se ejecuta localmente; WSL2 + CUDA |
| ffmpeg | Sí | Se usa para decodificar audio |
| Recolector de comentarios (Douyin/Bilibili/YouTube) | Opcional | Sin él, solo se puede interactuar escribiendo manualmente |
| Biblioteca de canciones | Opcional | Sin canciones, no habrá peticiones musicales |
| Cámara/software de transmisión (OBS, etc.) | Opcional | Solo hace falta para transmitir la imagen a una plataforma |

## 1. Cómo funciona

```
Navegador «Escenario» ──texto──▶ Puente local (FastAPI :8795) ──type9──▶ Vidu Cloud
       ▲                              │
       │                         LLM en streaming → dividir frases → TTS (local) → flujo PCM
       │                              │
       └── suscripción WebRTC al vídeo ◀── Vidu renderiza labios y acciones ──▶ canal RTC
```

- **Vidu solo se encarga de «convertirlo en imagen»**: recibe texto/audio, renderiza los labios, las expresiones y las acciones, y transmite el vídeo.
- **Todo lo demás se ejecuta localmente**: razonamiento del LLM, voz TTS, procesamiento de comentarios, canciones y descargas de transmisiones.
- El escenario es una página local (`http://127.0.0.1:8795/stage`); se controla desde el navegador y no necesita acceso público a Internet.

**Motivo de este diseño**: no hace falta pagar paquetes de ASR/LLM/TTS en la nube; el único coste es el renderizado de Vidu. La voz, la personalidad y la lista de canciones quedan bajo tu control.

## 2. Preparativos (paso a paso)

### 2.1 Cuenta de Vidu, avatar y biblioteca de acciones

1. Regístrate en <https://platform.vidu.cn> y añade saldo (1 crédito/segundo; no se puede iniciar una sesión con menos de 45 créditos).
2. Genera un `vda_xxx` en la página de «API Key», añádelo a `vidu.api_key` como se indica en la sección 3 y, a continuación, inicia el puente y abre el escenario siguiendo la sección 4.
3. En el escenario, abre **⚙ Ajustes → Biblioteca de recursos (avatar) → «⬆ Subir imagen y crear avatar»** y carga una imagen frontal de una sola persona de no más de 20 MB. Cuando termine el procesamiento, pulsa «Activar»; el escenario escribirá el ID del recurso en `avatar.avatar_id`. Después, pulsa «Iniciar conexión».
4. (Opcional) Crea una **biblioteca de acciones**, añade acciones y guarda su **library_id**. Si no creas ninguna, introduce `0` para usar la biblioteca predeterminada de la plataforma.

Si ya tienes un avatar, utiliza el [ID de recurso de avatar para transmisiones en directo](https://platform.vidu.cn/vidu-stream/doc/image-upload) de la cuenta a la que pertenece la API Key actual. Si aparece `avatar_id not found`, comprueba en la biblioteca de recursos del escenario que el avatar existe y que su procesamiento terminó correctamente. También puedes introducir una URL pública de una imagen individual en `avatar.image_uri` para conectarte directamente con esa imagen.

### 2.2 API Key del LLM

DeepSeek es la opción predeterminada (`https://api.deepseek.com`, modelo `deepseek-flash`).
Guarda la clave en un archivo de texto e indica la ruta en `config.json → llm.key_file`; también puedes usar la variable de entorno `DEEPSEEK_API_KEY`.

### 2.3 Entorno local

```powershell
# 1) Python 3.12 + uv
winget install --id Python.Python.3.12
pip install uv

# 2) Instalar dependencias
uv venv .venv --python 3.12
uv pip install -r requirements.txt --default-index https://pypi.tuna.tsinghua.edu.cn/simple

# 3) ffmpeg (el autor lo tiene en C:\ffmpeg7.1.1\bin; también puedes añadirlo a PATH)
ffmpeg -version
```

### 2.4 TTS: el paso que suele dar más problemas

> 🍎 **Usuarios de Mac: no sigan esta sección**. No necesitan WSL2 + OmniVoice. Cambien a la rama `mac`
> y sigan la solución de `README-MAC.md` (`say` / `edge-tts` / `mlx` / `siliconflow`, selección en caliente mediante `tts.provider`).

El proyecto **usa OmniVoice** (`tts.engine = "omnivoice"`) porque necesita admitir clonación de voz y cambio de voz durante una transmisión.

#### Opción A: OmniVoice + WSL2 (recomendada; es la configuración del autor)

Requisitos: WSL2 + Ubuntu 22.04 + controlador NVIDIA + al menos 8 GB de VRAM disponible (el autor midió un uso estable de aproximadamente 11 GB).

> 💡 **⚠️ Nota sobre un problema frecuente**: `demo_flashinfer.py` **no forma parte del OmniVoice original**.
> Es una capa de este proyecto (inicia el modelo como servicio en `:9877`, aplica aceleración FlashInfer/CUDA Graph y limpia automáticamente la caché de síntesis).
> Por eso, es normal que no aparezca tras clonar el repositorio original en `~/omnivoice-wsl/`; hay que copiarlo desde `tools/omnivoice/` de este repositorio.
> Instrucciones ilustradas y tabla de errores: **[tools/omnivoice/README.md](tools/omnivoice/README.md)**.

```bash
# ── Paso 1: clonar el upstream y crear el entorno (todo esto se ejecuta en Ubuntu 22.04 de WSL2) ──
sudo apt update && sudo apt install -y ffmpeg git
git clone https://github.com/k2-fsa/OmniVoice ~/omnivoice-wsl
cd ~/omnivoice-wsl

# Crear el entorno (Python 3.12; Blackwell / RTX serie 50 requiere cu13; cu129 dará requires GPUs with sm75)
uv venv .venv --python 3.12 && source .venv/bin/activate
uv pip install torch --index-url https://download.pytorch.org/whl/cu130
uv pip install flashinfer-python flashinfer-jit-cache
uv pip install -r requirements.txt

# ── Paso 2: copiar los scripts del servicio de este repositorio (¡importante!, faltan estos dos archivos) ──
# Sustituye <unidad>/<ruta-del-repositorio> por la ubicación real de tu clon
cp /mnt/d/<ruta-del-repositorio>/tools/omnivoice/{demo_flashinfer.py,start_server.sh} ~/omnivoice-wsl/
chmod +x ~/omnivoice-wsl/start_server.sh

# ── Paso 3: iniciar (el script comprueba primero 4 cosas: directorio / archivo de inicio / venv / si ya está ejecutándose) ──
bash ~/omnivoice-wsl/start_server.sh
# Si ya tienes el modelo localmente, indícalo para omitir la descarga automática:
#   bash ~/omnivoice-wsl/start_server.sh /mnt/e/llama-models/models/OmniVoice-bf16
```

> Si no indicas un modelo, el script lo busca en este orden: **argumento de línea de comandos → variable de entorno `OMNIVOICE_MODEL` → rutas locales habituales → descarga de `k2-fsa/OmniVoice` desde HuggingFace**.
> La primera descarga es de unos **10 GB** (10–60 minutos; solo se hace una vez). Si la red es lenta, puedes ejecutar antes `export HF_ENDPOINT=https://hf-mirror.com`.

Después de iniciar, comprueba desde Windows:

```powershell
curl.exe -s -o NUL -w "%{http_code}" http://127.0.0.1:9877/    # se espera 200
```

- En el modo de red reflejada de WSL2, usa `127.0.0.1:9877`.
- En el modo NAT predeterminado, usa la IP obtenida con `wsl hostname -I` y configúrala en `config.json → tts.omnivoice_base`.
- La IP de WSL2 puede cambiar al reiniciar; actualiza la configuración o usa el script de inicio automático.

**De dónde salen las voces**: `tts.voices_dir` apunta a un directorio con una subcarpeta por voz:

| Contenido de la carpeta | Tipo de voz | Ejemplo |
|---|---|---|
| `design.json` | Voz «diseñada» mediante atributos (género/edad/tono/dialecto; no necesita audio de referencia) | Voz madura |
| `ref_audio.wav` + `ref_text.txt` + `omnivoice.txt` | Voz clonada | Clonar a partir de una grabación propia |
| `ref_audio.wav` + `ref_text.txt` | Igual que la anterior, pero sin archivo de descripción | |

Requisitos del audio de referencia: **3–10 segundos, una sola frase, mono a 16 kHz, sin ruido de fondo**. `ref_text` debe coincidir exactamente con el audio.

#### Opción B: no instalar TTS todavía (prueba sin voz)

El puente puede iniciarse sin TTS: se puede abrir el escenario, conectar y ver cómo se mueve el avatar y aparecen los subtítulos, pero **no hablará**.
Sirve para comprobar primero la conexión con Vidu y el escenario, y configurar el TTS después.

### 2.5 (Opcional) Conectar comentarios: ejemplo con Douyin

**La opción más sencilla** es usar el repositorio complementario [Cyber Xiaoya · Recolector de comentarios en directo](https://github.com/cyber-xiaoya/cyber-xiaoya-danmaku).
Admite Douyin/Bilibili/YouTube/WeChat Channels; basta con configurar `tts.output` como `dh` (valor predeterminado):

```powershell
git clone https://github.com/cyber-xiaoya/cyber-xiaoya-danmaku.git
cd cyber-xiaoya-danmaku
copy config.example.json config.json      # introduce el ID de la sala
.venv\Scripts\python.exe reader.py       # Douyin también requiere douyinLive (véase abajo)
```

¿Solo quieres usar Douyin y no quieres ejecutar otro repositorio? Sigue estos tres pasos con el proyecto upstream público y el retransmisor incluido aquí:

---

Los comentarios de Douyin **no se pueden leer directamente desde la web** (requieren firma). La práctica habitual en la comunidad es iniciar un **servicio de recolección local**
y usar el retransmisor de este repositorio para enviar los mensajes al puente.

#### Tres pasos para Douyin

1. **Obtener el servicio de recolección**: proyecto de código abierto <https://github.com/jwwsjlm/douyinLive> (escrito en Go; incluye ws + http).
   Compílalo o descarga una versión publicada, modifica `config.yaml` (el puerto predeterminado es `1089`; añade la cookie de Douyin) e inícialo.
2. **Comprobar que está activo**:

   ```powershell
   curl.exe "http://127.0.0.1:1089/api/v1/rooms/<ID-de-sala>/status"
   ```

3. **Iniciar el retransmisor** (incluido en este repositorio, `tools/douyin_relay.py`, sin dependencias adicionales):

   ```powershell
   .venv\Scripts\python.exe tools\douyin_relay.py --room <ID-de-sala> --verbose
   ```

   Se conectará a `ws://127.0.0.1:1089/ws/<ID-de-sala>` y convertirá los **comentarios** y **regalos** en
   `POST http://127.0.0.1:8795/api/danmaku`.
   Cuando funcione, aparecerán entradas `【Comentario】` en «Subtítulos / Eventos», a la derecha del escenario.

> El retransmisor solo «convierte y reenvía»; no depende de la implementación interna del recolector. Puedes cambiarlo por otro recolector siempre que envíe el mismo
> JSON (`method` / `user.nickname` / `content` / `gift`).
> ⚠️ El usuario es responsable de los riesgos de cumplimiento de las herramientas de terceros y de la plataforma; este proyecto solo proporciona el endpoint `/api/danmaku`.

#### Otras plataformas / crear tu propio recolector

El puente acepta solicitudes con este formato:

```http
POST http://127.0.0.1:8795/api/danmaku
Content-Type: application/json

{"nick":"Nombre del espectador","content":"Texto del comentario","platform":"bilibili","text":"Texto que se leerá en voz alta"}
```

Los eventos de regalos también incluyen `kind:"gift"`, `gift_item`, `gift_num` y `gift_value` (valor convertido a diamantes).

### 2.6 (Opcional) Lista de canciones

Coloca archivos mp3/flac/wav en `audio/` y aparecerán en «🎵 Lista de canciones» del escenario.
Para mostrar la letra línea por línea, se necesita `lyrics-cache/<nombre-de-canción>.lrc.json` (se genera con `tools/lyrics_align.py`; requiere un entorno ASR).
**No añadas canciones al repositorio** (`.gitignore` las excluye y los derechos de autor tampoco lo permiten).

## 3. Configurar `config.json`

```powershell
copy config.example.json config.json
```

| Campo | Qué introducir |
|---|---|
| `vidu.api_key` | Tu `vda_...` |
| `avatar.avatar_id` | Se rellena automáticamente al activar un avatar desde la biblioteca del escenario. También puedes introducir manualmente el ID de un recurso de avatar para transmisiones en directo |
| `avatar.image_uri` | Opcional; URL pública de una imagen para conectarse directamente. Se usa una u otra: `avatar.avatar_id` o `avatar.image_uri` |
| `action.library_id` | ID de la biblioteca de acciones; introduce `"0"` si no creaste una |
| `rtc.mode` | `managed` (gestionado por la plataforma, recomendado) o `customer` (RTC propio; requiere `rtc.artc.*`) |
| `llm.key_file` | Ruta al archivo de texto que contiene la clave |
| `llm.system_prompt` | **La personalidad que quieras usar** (la plantilla es solo un ejemplo; cámbiala) |
| `tts.omnivoice_base` | Dirección de OmniVoice; predeterminado: `http://127.0.0.1:9877` |
| `tts.voices_dir` | Directorio de voces |
| `tts.files_dir` | Directorio de canciones; predeterminado: `audio` |
| `bridge.port` | Puerto predeterminado: 8795 |

`config.json` contiene claves y ya está excluido mediante `.gitignore`; no lo subas al repositorio.

## 4. Iniciar

```powershell
# Iniciar solo el puente y el escenario (la opción más sencilla)
.venv\Scripts\python.exe -m src.main

# O usar el script integral: puente + TTS + comentarios + abrir el escenario (omite automáticamente los componentes que falten)
Doble clic en 启动-组件版全链路.cmd
```

Abre <http://127.0.0.1:8795/stage>, pulsa «Iniciar conexión» y espera entre 5 y 15 segundos a que aparezca la imagen.

> ⚠️ La conexión inicia el cobro (1 crédito/segundo). Pulsa «Desconectar» cuando termines de probar.

## 5. Qué puedes hacer desde el escenario

| Zona | Función |
|---|---|
| Centro | Imagen del avatar + subtítulos + efectos de instrucciones de acción (solo muestra las instrucciones detectadas en los comentarios) |
| Campo de texto inferior | Escribir para conversar (LLM → TTS → voz) |
| 🎬 Envío directo | Enviar una instrucción de acción directamente a Vidu, sin pasar por el LLM (el avatar la ejecuta en silencio) |
| 🕹 Instrucciones rápidas | Pulsa para enviar; en modo edición puedes arrastrar para ordenar, cambiar nombres y crear nuevas |
| 🎵 Lista de canciones | Reproducir canciones (con subtítulos de letras) |
| 🖼 Imagen de referencia | Cambiar ropa, tomar un producto o cambiar el fondo |
| ⏺ Grabación automática | Pide al servidor de Vidu que grabe la sesión y descarga el archivo automáticamente al terminar |
| ⚙ Ajustes | Voz, saludo inicial, posición de subtítulos, lista de palabras bloqueadas, etc. |

> 📌 **Los grupos de instrucciones rápidas solo incluyen ejemplos**: 🍉 comida y bebida (14), 💇 apariencia (11), 🎭 antropomorfismo (10) y 🎁 sacar objetos (8).
> Las 10 instrucciones antropomórficas son ejemplos aleatorios. Añade tus propias acciones en «🕹 Instrucciones rápidas → ✏️ Editar» (permite ordenar arrastrando, renombrar con doble clic, mover entre grupos y ⇩ exportar / ⇧ importar).

## 6. Preguntas frecuentes

**P: ¿No conecta con Vidu / aparece 401?**
Comprueba que `vidu.api_key` sea correcta y que el saldo no esté por debajo de 45 créditos (en ese caso no se podrá iniciar la sesión).

**P: ¿No se oye la voz?**
En el 99 % de los casos, el TTS no se ha iniciado. Primero ejecuta `curl http://127.0.0.1:9877/` y comprueba que devuelve 200; después de reiniciar WSL2, hay que volver a iniciar el servicio.

**P: ¿No conecta con 9877 después de reiniciar WSL2?**
La IP ha cambiado. Consulta la nueva con `wsl hostname -I` y actualiza `tts.omnivoice_base`, o usa el modo de red reflejada para conectarte mediante `127.0.0.1`.

**P: ¿La imagen se congela o el habla tiene mucha latencia?**
Comprueba primero el uso de la GPU. Si el TTS y el renderizado compiten por la VRAM, reduce la cantidad de `--graph-buckets` de OmniVoice.

**P: ¿No se descarga la grabación?**
El cierre del archivo en Vidu puede tardar de unos minutos a varias decenas de minutos; puedes volver a intentarlo manualmente desde «↻ Obtener grabación».

**P: ¿Se puede cambiar a otro TTS?**
En el código, `tts.engine` solo implementa actualmente `omnivoice`; para añadir Edge-TTS / GPT-SoVITS hay que escribir un adaptador (basta con añadir una clase en `src/tts/`).

## 7. Qué **no** incluye el repositorio

Para evitar que descargues el proyecto y luego descubras que no puedes ejecutarlo, esta es la lista explícita de lo que el autor **ha decidido no incluir**:

- ❌ Avatar (imagen/vídeo/modelo del avatar): debes subirlo tú a Vidu.
- ❌ Voz clonada (audio de referencia y modelo de voz).
- ❌ Texto de personalidad, guiones, canciones y contenido de la biblioteca de acciones.
- ❌ Cualquier API Key, cookie o credencial de cuenta.
- ❌ Pesos del modelo OmniVoice (varios GB), entorno de dependencias de Python (más de 2 GB) y archivos de audio de canciones.
- ❌ Recolector de comentarios (es otro proyecto; véase §2.5).

**No es por ocultar nada**: el avatar, la voz y la personalidad son propios de cada streamer; excluirlos también evita la reventa del proyecto. El código está completo; lo que falta es tu propio contenido.

## 8. Licencia

- **Código**: [GNU AGPL-3.0](./LICENSE)
- **Recursos y marca**: véase [NOTICE](./NOTICE); no están incluidos en la licencia AGPL.
- Las dependencias de terceros se enumeran en `requirements.txt`.

## 9. Sobre la reventa

El **código de este proyecto es gratuito y lo será siempre**; no lo venderemos en ninguna plataforma.

> ⚠️ **Este proyecto no tiene grupos oficiales de QQ o WeChat, ni vende cursos o servicios de instalación.**
> Cualquier cobro bajo nombres como «grupo oficial de soporte», «versión interna», «versión autorizada» o «instalación por encargo» no proviene de mí; bloquéalo directamente.

Si encuentras a alguien vendiéndolo, comparte el enlace en un [Issue](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues).
También se advierte a los compradores: las copias pirateadas no reciben actualizaciones ni soporte, y nadie se hará responsable si hay problemas.

## 10. Sigue al autor

Cyber Xiaoya es un proyecto de código abierto que desarrollo (**天工开帧**) en mi tiempo libre. Si quieres verla en directo, pedir novedades o hablar sobre los detalles de implementación, puedes encontrarme aquí:

| Plataforma | Enlace |
|---|---|
| 🎵 Douyin | <https://v.douyin.com/BgCJXnllitM/> |
| 📺 Bilibili | <https://space.bilibili.com/11946287> |
| ▶️ YouTube | <https://www.youtube.com/@jintaoyi> |
| ✖️ X / Twitter | <https://x.com/yijt1339303> |
| 📝 Blog · tutoriales | <https://www.19980303.xyz/> |
| 💻 GitHub | <https://github.com/beiyege-01> |

> Para preguntas sobre el proyecto, **usa preferentemente los [Issues de este repositorio](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues)**: son públicos y así otras personas podrán encontrar las respuestas; los mensajes privados pueden perderse.
> Para ver una demostración, busca «天工开帧» en Douyin; suele haber transmisiones por la noche.

---

## 🤝 Construcción colaborativa · Colaboradores

Este proyecto **ha mejorado gracias a la comunidad desde el primer día**. Los cambios que aparecen a continuación no los escribió una sola persona:
algunos ya se usan en transmisiones, otros se integraron en la rama `mac` pero aún no en `main`, y otros siguen siendo propuestas. Se indica claramente el estado de cada uno.

> ⚠️ **Estado de las ramas (importante)**: la rama `main` **no incluye** la adaptación para macOS (`src/tts/` solo contiene OmniVoice).
> Los usuarios de Mac / Apple Silicon deben ejecutar `git checkout mac` (incluye los cuatro proveedores `say` / `edge-tts` / `siliconflow` / `mlx`).
> Consulta `README-MAC.md` en esa rama. Las diferencias entre las dos ramas se indican en la columna «Estado» de la tabla siguiente.

### Contribuciones de la comunidad (quién hizo qué)

| Colaborador | Contribución | Dónde está disponible |
|---|---|---|
| [**@PyGuy2**](https://github.com/PyGuy2) | **Colaborador principal de la versión de código abierto**: inicialización y anonimización del repositorio (personalidad reemplazada por una plantilla genérica y rutas personales eliminadas), README completo para empezar desde cero, retransmisor de comentarios de Douyin `tools/douyin_relay.py`, grupos de acciones del escenario reducidos a 10 ejemplos aleatorios, recursos de demostración y capturas del escenario en `assets/`, scripts `demo_flashinfer.py` + `start_server.sh` en `tools/omnivoice/` (resuelven el error de archivos ausentes al instalar), `.gitattributes` fija `.sh/.py` a LF, sincronización de funciones de un repositorio privado del 2026-11-02 (secuencias fijas / VIP / bienvenida a miembros / panel de estadísticas / prioridad de acciones) | **main ✅** · 17 commits |
| [**@innocent123**](https://github.com/innocent123) | **Adaptación para macOS (Apple Silicon)**: cuatro proveedores TTS nuevos (`say` sin conexión del sistema / `edge-tts` en línea gratuito / `siliconflow` CosyVoice2 con clonación / `mlx` OmniVoice local), selección en caliente de `tts.provider` y fábrica unificada, script de inicio con un clic para Mac + `README-MAC.md`, conexión directa de señalización wss (corrige el error `python-socks` en macOS al seguir el proxy del sistema), corrección de la posición de `avatar.avatar_id` en `config.example.json` | **`main`** · PR [#4](https://github.com/cyber-xiaoya/cyber-xiaoya-live/pull/4) / [#7](https://github.com/cyber-xiaoya/cyber-xiaoya-live/pull/7); probado por el colaborador en M4 Pro / 24 GB |
| [**@014-code**](https://github.com/014-code) | **Identificación de dos errores importantes**: ① en el modo customer + trtc, el AppID del cliente que veía la transmisión leía por error `rtc.artc.app_id` ([#1](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues/1)); ② cuando fallaba `conn_init`, no se cerraba el WebSocket ya conectado y se filtraban conexiones ([#2](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues/2)) | **main ✅** corregido (#1 ahora usa `trtc.sdk_app_id` en `engine.py`; #2 cierra la conexión en la ruta de error) |
| [**@huangyangke**](https://github.com/huangyangke) | **Sugerencia de producto**: usar un modelo como JEV para distinguir si «el espectador pide una acción» o «solo conversa», reduciendo falsos positivos ([#5](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues/5)) | **Aún sin implementar** · issue [#5](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues/5) abierto; se aceptan colaboradores |

> Si también has contribuido con código, documentación o traducciones y no apareces aquí, abre un [Issue](https://github.com/cyber-xiaoya/cyber-xiaoya-live/issues) para recordármelo. Ha sido un descuido mío; no significa que tu contribución no sea importante.

### En qué puedes colaborar (hace falta ayuda en todas estas áreas)

| Área | Qué puedes hacer |
|---|---|
| **Compatibilidad con plataformas** | Inicio con un clic en Linux, imagen Docker, ejecutar el puente en dispositivos ARM (Orange Pi / Raspberry Pi) |
| **TTS** | Añadir más proveedores (GPT-SoVITS, Fish-Speech, IndexTTS…), simplificar la clonación de voz |
| **Biblioteca de acciones** | Añadir acciones antropomórficas y secuencias combinadas a `docs/动作指令清单.md`; aclarar los movimientos posibles para un avatar de medio cuerpo |
| **Plataformas de comentarios** | Añadir más plataformas (Kuaishou, WeChat Channels, Twitch…) al [recolector complementario](https://github.com/cyber-xiaoya/cyber-xiaoya-danmaku) |
| **Documentación / traducciones** | Traducir este README al inglés; grabar un tutorial en vídeo para empezar desde cero |
| **Personalidad / prompts** | Proporcionar plantillas genéricas de personalidad y ejemplos de prompts de sistema con distintos tonos |
| **Informes de problemas** | Una de las contribuciones más útiles: **describir los problemas en un Issue** (incluye registros y pasos para reproducirlos); es cien veces más útil que decir «no funciona» |

### Cómo colaborar

```
① Dedica 5 minutos a revisar la lista de Issues para evitar duplicados.
② Cambios pequeños (documentación, corrección de una línea) → envía un PR directamente a main.
③ Cambios grandes (nuevo proveedor, plataforma o estructura de directorios) → abre primero un Issue con la propuesta para evitar trabajo en vano.
④ Cambios relacionados con macOS → envía el PR a la rama mac (la adaptación aún no se ha integrado en main; consulta README-MAC.md).
⑤ Estilo del código: sigue los archivos existentes y no añadas dependencias pesadas (el proyecto se mantiene ligero deliberadamente).
```

**La licencia es AGPL-3.0**: el código que aportes se distribuirá bajo la misma licencia; tu atribución permanecerá en el historial de Git y en esta lista de colaboradores.

---

## Registro de cambios

### 2026-11-13

**Documentación**
- 🤝 Añadida la sección «Construcción colaborativa · Colaboradores»: enumera contribuciones de la comunidad integradas (adaptación para macOS / dos errores importantes / sugerencia de producto) y siete áreas en las que colaborar (plataformas, proveedores TTS, biblioteca de acciones, plataformas de comentarios, traducciones, plantillas de personalidad e informes de problemas).
- Aclaradas las rutas para los PR: los cambios pequeños van directamente a `main`, los de macOS a `mac` y las propuestas grandes empiezan con un Issue.

### 2026-11-02

**Novedades**
- 🎬 **Secuencias fijas**: rotación aleatoria de varios grupos de acciones (intervalo configurable de 2 segundos entre acciones y 15 segundos entre grupos); dentro de cada grupo se puede elegir orden aleatorio o secuencial. Está en las pestañas **Acciones / Secuencias** del panel «🕹 Instrucciones rápidas».
- 🎯 **Selector de acciones para secuencias**: añade acciones existentes desde los grupos de instrucciones rápidas sin tener que escribir los comandos.
- ⭐ **VIP de 99 diamantes**: si el precio unitario de un regalo supera 99 diamantes, el avatar lo «saca y lo muestra junto a la cara» siguiendo una plantilla; ese espectador obtiene la máxima prioridad de acciones durante la sesión.
- ⭐ **Bienvenida exclusiva a miembros**: cuando entra un espectador de la lista, el avatar pronuncia un saludo personalizado con su nombre (se pone en cola durante una canción y no la interrumpe).
- 📊 **Panel de estadísticas de la sesión**: uso de tokens / créditos de Vidu consumidos / diamantes de regalos / turnos de memoria restantes. Se muestra en pantalla, **se puede arrastrar a cualquier posición** (doble clic para restablecer) y se controla desde el interruptor «📊 Estadísticas» de la barra superior.
- 🚫 **Filtro de palabras sensibles en el habla** + excepción de la lista negra de acciones para el canal del operador (las acciones manuales, directas y secuenciadas no se bloquean por error).

**Mejoras**
- Núcleo de prioridad de acciones: acciones VIP > clics manuales > secuencias fijas > comentarios (los comentarios ya no se descartan por una secuencia; se ponen en cola).
- Animación interpolada cuando cambian los números y separadores de miles en cifras grandes.
- Corregido un problema antiguo: el DOM sin cerrar del panel de secuencias hacía que se descartara el script.

**Despliegue**
- `start-component-stack.ps1` y los scripts de inicio ahora admiten los cambios de IP de WSL2 (priorizan `127.0.0.1` y, si falla, recurren a la IP de la red local).
