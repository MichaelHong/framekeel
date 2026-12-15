[English](README.md) · [简体中文](README.zh-CN.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**Del guion al montaje, plano a plano.** FrameKeel Studio es un espacio de producción local para cineastas independientes, equipos de animación y estudios de publicidad. Si el cliente pide otra toma, compara versiones y cambia solo ese fragmento sin tocar el resto del montaje.

[Descargar FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Notas de versión](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

Descarga gratuita de la edición comunitaria. Probada en Mac con chip de Apple, macOS y Chrome. Interfaz y guías en siete idiomas. El inglés es el idioma inicial. Cámbialo bajo el logotipo o en Ajustes del lienzo. El navegador recordará tu elección. Para empezar no necesitas cuenta ni clave. La generación en la nube se cobra aparte.

![Comparación de modelos de vídeo, precios orientativos y valoraciones locales en FrameKeel Studio](screenshots/compare.png)

## Qué puedes hacer

- Convierte el guion en acciones y planos editables. Separa las indicaciones del fotograma inicial, el movimiento de cámara y la continuidad. Reutiliza referencias de personajes, decorados y objetos.
- Decide cómo producir cada plano: mueve la cámara sobre ilustraciones por capas, monta material existente o solicita un vídeo generado. Con Blender puedes ensayar encuadres e iluminar productos.
- Compara modelos de imagen, vídeo, voz, música y lenguaje mediante precios orientativos y pruebas A/B con muestras propias.
- Recorta tomas, sincroniza diálogos y subtítulos, mezcla música y exporta en el equipo. Localiza problemas por código de tiempo y separa la entrega al cliente del archivo de producción.

## Descarga e instalación en macOS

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

- En `Ajustes de modelos` → `Comparar modelos`, elige `Imágenes`. Selecciona dos modelos y carga una muestra local distinta para cada uno. Puedes puntuarlas sin generar nada.
- Elige `Nuevo proyecto de cine` para una película o `Anuncio de vídeo` para un anuncio. Vuelve a los proyectos guardados desde `Todos los proyectos`.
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

FrameKeel Studio · Community v62 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
