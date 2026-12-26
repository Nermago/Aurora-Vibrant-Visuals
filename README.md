# Aurora Vibrant Visuals

Instalador para **Minecraft Bedrock en Windows** que le agrega a **Vibrant Visuals** nubes con volumen, viento, charcos y un End nuevo. **No es un pack:** se combina con el pack de luz y de texturas que quieras.

> **[English below](#english)**

![Nubes con volumen](imagenes/nubes.jpg)
*Nubes de Aurora con el pack Definitive Vibrant Visuals.*

## [Descargar Aurora_VV_Windows.zip](../../releases/latest)

## Qué agrega

Tú eliges qué partes instalar:

| Parte | Qué hace |
|---|---|
| **1. Nubes y cielo** | Nubes con volumen que también se reflejan, cielo cerrado con lluvia, arcoíris cuando llueve de día y auroras boreales algunas noches |
| **2. Viento** | Se mueven de verdad las hojas, el pasto, las flores, los cultivos, las lianas y los faroles colgados |
| **3. Charcos** | Con lluvia, el suelo a cielo abierto se moja y refleja |
| **Olas (opcional)** | El instalador te pregunta: dejar las olas de tu pack o poner las de Aurora, más marcadas |
| **End (opcional)** | El instalador te pregunta: dejar el de tu pack, una **nebulosa morada** o un **agujero negro con planetas** |

![Hojas y lianas moviéndose con el viento](imagenes/viento.gif)
*Viento en las hojas y las lianas, grabado en el juego.*

![Charcos con lluvia](imagenes/charcos.jpg)
*Charcos con lluvia, de noche.*

### El End con distintos packs

La nebulosa se suma al cielo de tu pack: su niebla y sus destellos se siguen viendo.

| Definitive Vibrant Visuals | Prizma Visuals | Solace |
|---|---|---|
| ![End con Definitive](imagenes/end-definitive.jpg) | ![End con Prizma](imagenes/end-prizma.jpg) | ![End con Solace](imagenes/end-solace.jpg) |

Estos packs son de sus autores y no vienen incluidos.

## Qué necesitas

- Windows 10 u 11 y Minecraft Bedrock con **Vibrant Visuals** funcionando.
- Una tarjeta de video con **DirectX 12**.
- **Python** (gratis). Recomendado: [**Python 3.12.10** de 64 bits](https://www.python.org/downloads/release/python-31210/). En esa página baja hasta *Files*, descarga **Windows installer (64-bit)**, ábrelo y pulsa **Install Now**. Solo instálalo: no cambies ninguna opción. Si ya tienes Python 3.10 o más nuevo, no hace falta.
- Internet la primera vez, para bajar Lazurite.

Por ahora no hay versión para celulares ni consolas.

## Cómo se instala

1. Instala **Python** si no lo tienes (ver arriba) y cierra Minecraft.
2. Descarga **Aurora_VV_Windows.zip** y descomprímelo completo.
3. Abre la carpeta `Aurora Vibrant Visuals`, haz doble clic en `Instalar_Aurora_VV.bat` y acepta el permiso de administrador.
4. Elige las partes y contesta las preguntas de las olas y del End. Tarda 1 o 2 minutos.
5. Abre Minecraft y elige **Vibrant Visuals** en *Ajustes > Video*.

> **¿Windows o tu antivirus dicen que puede ser peligroso?** Puede pasar, porque el instalador no tiene firma digital y pide permiso de administrador. No es un virus: solo modifica archivos de Minecraft y, si te falta, baja Lazurite. El código de Aurora está a la vista en la carpeta `archivos`; lo único ya compilado es la herramienta de Microsoft, en `archivos/dxc`. Si sale "Windows protegió su PC", pulsa **Más información > Ejecutar de todas formas**, solo si lo descargaste de esta página. No apagues tu antivirus: si lo bloquea, avísame en *Issues*.

**Recomendado:** apaga **Renderizar nubes** en *Ajustes > Video*, para que no se encimen las nubes del juego. Lo demás déjalo a tu gusto.

**Para cambiar de opinión**, abre otra vez el instalador y elige otras partes. **Para quitarlo todo**, usa `Desinstalar_Aurora_VV.bat`.

## Preguntas frecuentes

**¿Funciona con mi pack?** Está hecho para combinarse con cualquiera, y se probó completo con Definitive, y el End también con Prizma y Solace. La luz y los colores los pone tu pack, así que cambia un poco con cada uno.

**Minecraft se actualizó y ya no se ve.** Vuelve a abrir el instalador. Si dice que no se pudo, hace falta una versión nueva de Aurora; en ese caso no cambia nada en tu juego.

**¿Por qué pide permiso de administrador?** Porque cambia archivos en la carpeta de Minecraft. Antes guarda un respaldo del índice de materiales, y los originales del juego no se tocan.

**¿Cambia el trazado de rayos (RTX)?** No. Para ese modo existe [Aurora RT](https://github.com/Nermago/Aurora-RT).

**¿Baja los FPS?** Puede bajarlos, sobre todo por las nubes. Si te pasa, instala solo las partes que más te gusten.

**Encontré un error.** Escríbelo en la pestaña *Issues* con una captura, el pack que usas, tu tarjeta de video y tu versión de Minecraft.

## Créditos y licencia

Ver [CREDITOS.md](CREDITOS.md). Licencia MIT (ver [LICENSE](LICENSE)); las herramientas de Microsoft incluidas en el .zip tienen sus propias licencias.

No es un producto oficial de Minecraft. No está aprobado por Mojang o Microsoft ni asociado con ellos. No incluye archivos del juego: modifica una copia de los tuyos en tu PC.

---

<a id="english"></a>

# Aurora Vibrant Visuals (English)

An installer for **Minecraft Bedrock on Windows** that adds volumetric clouds, wind, puddles and a new End to **Vibrant Visuals**. **It is not a pack:** combine it with any lighting or texture pack you like.

## [Download Aurora_VV_Windows.zip](../../releases/latest)

## What it adds

You choose which parts to install:

| Part | What it does |
|---|---|
| **1. Clouds and sky** | Volumetric clouds that also show in reflections, overcast skies in rain, rainbows in daytime rain and northern lights on some nights |
| **2. Wind** | Leaves, grass, flowers, crops, vines and hanging lanterns really move |
| **3. Puddles** | Ground under open sky gets wet and reflective in the rain |
| **Waves (optional)** | The installer asks: keep the waves from your pack or use Aurora's stronger ones |
| **The End (optional)** | The installer asks: keep the one from your pack, a **purple nebula**, or a **black hole with planets** |

![Leaves and vines moving in the wind](imagenes/viento.gif)

The nebula is added to the sky of your pack, so its fog and flashes stay visible. The packs shown in the pictures belong to their authors and are not included.

## Requirements

- Windows 10 or 11 and Minecraft Bedrock with **Vibrant Visuals** working.
- A graphics card with **DirectX 12**.
- **Python** (free). Recommended: [**Python 3.12.10**, 64-bit](https://www.python.org/downloads/release/python-31210/). On that page scroll down to *Files*, download **Windows installer (64-bit)**, open it and click **Install Now**. Just install it: don't change any option. If you already have Python 3.10 or newer, skip this.
- Internet the first time, to download Lazurite.

There is no mobile or console version for now.

## How to install

1. Install **Python** if you don't have it (see above) and close Minecraft.
2. Download **Aurora_VV_Windows.zip** and extract all of it.
3. Open the `Aurora Vibrant Visuals` folder, double-click `Instalar_Aurora_VV.bat` and accept the administrator prompt.
4. Pick the parts and answer the questions about the waves and the End. It takes 1 or 2 minutes.
5. Open Minecraft and choose **Vibrant Visuals** in *Settings > Video*.

> **Does Windows or your antivirus say it may be dangerous?** That can happen because the installer is not digitally signed and asks for administrator permission. It is not a virus: it only modifies Minecraft files and, if missing, downloads Lazurite. Aurora's code can be read in the `archivos` folder; the only compiled part is Microsoft's tool, in `archivos/dxc`. If you see "Windows protected your PC", click **More info > Run anyway**, only if you downloaded it from this page. Don't turn off your antivirus: if it blocks the installer, let me know in *Issues*.

**Recommended:** turn off **Render Clouds** in *Settings > Video* so the game's clouds don't overlap. Leave everything else as you like.

**Changed your mind?** Run the installer again and pick other parts. **To remove everything**, use `Desinstalar_Aurora_VV.bat`.

## FAQ

**Does it work with my pack?** It is made to combine with any pack and was fully tested with Definitive, and the End also with Prizma and Solace. Light and colors come from your pack, so it looks a bit different with each one.

**Minecraft updated and it is gone.** Run the installer again. If it says it failed, a new Aurora version is needed; nothing is changed in your game in that case.

**Why does it ask for administrator permission?** Because it changes files in the Minecraft folder. It backs up the material index first, and the original game files are not modified.

**Does it change ray tracing (RTX)?** No. For that mode there is [Aurora RT](https://github.com/Nermago/Aurora-RT).

**Does it lower FPS?** It can, mostly because of the clouds. If so, install only the parts you like most.

**I found a bug.** Open an *Issue* with a screenshot, the pack you use, your graphics card and your Minecraft version.

## Credits and license

See [CREDITOS.md](CREDITOS.md). MIT License (see [LICENSE](LICENSE)); the Microsoft tools included in the .zip have their own licenses.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft. No game files are included: it patches a copy of yours on your PC.
