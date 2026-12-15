[English](README.md) · [简体中文](README.zh-CN.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**Un lienzo infinito para cine, publicidad y animación 3D.** FrameKeel Studio reúne guion, referencias, planos y montaje en un proyecto local. Sigue una escena hasta el corte final o vuelve al único plano que necesita otra toma.

[Descargar FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Notas de versión](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

![Last Signal · A la izquierda, guion y referencia de Pip; en el centro, el desglose; a la derecha, tres estudios de encuadre importados.](screenshots/canvas.png)

*Last Signal · A la izquierda, guion y referencia de Pip; en el centro, el desglose; a la derecha, tres estudios de encuadre importados.*

## Lienzo infinito | Del guion a la secuencia

Arrastra nodos de texto, imagen y vídeo y conéctalos para indicar qué referencias usa cada plano. Aléjate para ver la secuencia o sigue una conexión hasta el diseño del personaje. Ordena el lienzo por etapas de producción o en cuadrícula.

Dedica un lienzo a cada escena o duplica uno para probar otro comienzo. Reutiliza personajes, escenarios y objetos de la biblioteca. Mover una tarjeta no altera el montaje: el orden de reproducción se decide en la línea de tiempo.

### Cine y series | Un giro en tres planos

Entre interferencias se oye: «Pip, vuelve a casa». Un plano general muestra lo lejos que está. La cámara se acerca a sus ojos iluminados. Un destello azul en el receptor nos da la respuesta sin otra línea de diálogo.

- Extrae momentos narrativos editables o pasa directamente al desglose. Define encuadre, movimiento, luz, diálogo, sonido y duración.
- Separa la composición del primer fotograma de la acción. Combina tomas generadas por IA, metraje propio y paralaje 2.5D con ilustraciones por capas.
- Reproduce y compara versiones del plano. Sustituye solo el segundo en la línea de tiempo y conserva la toma anterior.

### Publicidad | De la imagen principal al anuncio

Planifica la foto del producto con referencias distintas para composición, acabado e iluminación. Pasa al anuncio en vídeo sin salir del proyecto y reutiliza el material guardado.

![Sunbeam · Vista de la cámara, detalle de la lente y botón del obturador al ritmo de la música.](screenshots/ad.png)

*Sunbeam · Vista de la cámara, detalle de la lente y botón del obturador al ritmo de la música.*

«Mantén el naranja y suaviza el reflejo». Compara las dos versiones del plano 02 con la foto del producto. Cambia ese detalle sin tocar la apertura ni el clic final. Para respetar la geometría exacta, utiliza el modelo 3D en el estudio virtual.

### Animación 3D | Del movimiento a la luz

En Blender, ensaya posiciones, oclusiones y trayectorias con un modelo sin texturas. Guarda el encuadre como guía y usa la ilustración final para definir colores y materiales.

![Estudio virtual · Primer fotograma renderizado en Cycles con un objetivo de 50 mm y claves de cámara en los fotogramas 1 y 96.](screenshots/studio.png)

*Estudio virtual · Primer fotograma renderizado en Cycles con un objetivo de 50 mm y claves de cámara en los fotogramas 1 y 96.*

Importa un archivo .blend preparado. Anima la órbita de cámara, el giro del producto o el paso de una luz. Comprueba el encuadre en Workbench, la iluminación en Eevee y los reflejos en Cycles. Prueba seis fotogramas con los ajustes finales, estima el tiempo y devuelve el vídeo al plano. Blender se instala aparte y se usa para modelar y crear los esqueletos.

### Montaje y entrega | Del código de tiempo al plano

Recorta, sincroniza voces y subtítulos, mezcla música y exporta un MP4 local con FFmpeg. Desde el control de calidad vuelve al instante y plano afectados. Entrega al cliente la versión elegida y archiva aparte el proyecto editable.

Compara funciones, precios orientativos y muestras propias de modelos de imagen, vídeo, voz, música y lenguaje. Las imágenes de estos ejemplos se hicieron en Blender. No se incluyen los proyectos ni se evalúa aquí la calidad de ningún modelo.

[Comparación de modelos de vídeo, precios orientativos y valoraciones locales en FrameKeel Studio](screenshots/compare.png)

## Descarga e instalación en macOS

Descarga gratuita de la edición comunitaria. Probada en Mac con chip de Apple, macOS y Chrome. Interfaz y guías en siete idiomas. El inglés es el idioma inicial. Cámbialo bajo el logotipo o en Ajustes del lienzo. El navegador recordará tu elección. Para empezar no necesitas cuenta ni clave. La generación en la nube se cobra aparte.

[Node.js 24 LTS](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html)

Instala Node.js 24 LTS. Descarga `FrameKeel-Studio.zip` desde el enlace superior, no el paquete `Source code` de GitHub. Haz doble clic para descomprimirlo. En Terminal escribe `cd` y un espacio, arrastra la carpeta que contiene `start.mjs` y pulsa Intro. Ejecuta estas dos líneas. No hace falta `npm install`.

```sh
node --version
node start.mjs
```

[http://127.0.0.1:5489/](http://127.0.0.1:5489/) · Abre esta dirección en Chrome y deja Terminal en ejecución. El enlace `Inicio rápido` de la página inicial abre las guías locales. Para volver a empezar, ejecuta `node start.mjs` en la misma carpeta.

Para analizar y exportar archivos locales instala FFmpeg y ffprobe y añádelos a PATH. Comprueba ambos comandos en la misma terminal antes de iniciar la aplicación. Blender y Edge TTS se instalan por separado y son opcionales.

```sh
ffmpeg -version
ffprobe -version
```

## Primeros pasos sin gastar créditos

- Crea un proyecto de cine, conecta un guion y una imagen y ordena el lienzo por etapas. Ajusta la vista, guarda y vuelve a abrir el proyecto.
- En `Ajustes de modelos` → `Comparar modelos`, elige `Imágenes`. Selecciona dos modelos y carga una muestra local distinta para cada uno. Puedes puntuarlas sin generar nada.
- Cuando tengas un vídeo aprobado, abre `Producción` → `Línea de tiempo`, añádelo con + y recórtalo. Selecciona `Renderizar y exportar` → `Renderizar vídeo localmente` para revisar y confirmar la exportación local.

## Archivos y proveedores

Opcional: tras el primer inicio, edita `$HOME/.ai-video-board-community/providers.env` como texto plano. Introduce solo tus propias claves, por ejemplo `DEEPSEEK_API_KEY`. Restringe el acceso con el siguiente comando y reinicia. Nunca pegues claves en instrucciones ni en nombres de modelos.

```sh
chmod 600 ~/.ai-video-board-community/providers.env
```

El proyecto se almacena localmente. Las funciones en línea envían el material pertinente al proveedor elegido. Comprueba el coste antes de confirmar. Suno se abre por separado: crea allí la música, descárgala e impórtala. No se incluyen cuentas ni créditos.

Guarda, espera a que terminen las tareas y pulsa `Ctrl+C` en Terminal. Antes de actualizar, haz una copia privada de `$HOME/.ai-video-board-community/`. Contiene tus proyectos y claves. No compartas la carpeta ni los registros privados, y no expongas los puertos 5489 y 5490 a Internet.

## Solución de problemas

- Si falla `node --version`, instala Node.js 24 y vuelve a abrir Terminal. Si falta `start.mjs`, comprueba la carpeta descomprimida.
- Si la página no se abre, consulta Terminal, detén la instancia anterior y comprueba que los puertos 5489 y 5490 estén libres. Usa la dirección local, no index.html.

FrameKeel Studio · Community v63 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
