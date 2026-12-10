# Registro de cambios

Todos los cambios importantes de i-cut se anotan aquí. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen [Versionado Semántico](https://semver.org/lang/es/).

## [Sin publicar]

### Cambiado
- Importar vídeos ya no espera a copiarlos al almacenamiento del dispositivo: el clip aparece en cuanto se lee y la copia sigue por detrás, con un aviso «Guardando… en el dispositivo».

## [0.1.0] - 2026-11-19

Primera versión pública.

### Editor
- Proyectos guardados en el dispositivo con portada, guardado automático, duplicar, renombrar y borrar.
- Línea de tiempo táctil con zoom, mover y recortar clips, dividir, duplicar, congelar fotograma, separar el audio y silenciar.
- Vídeos superpuestos (imagen en imagen) y croma para quitar fondos verdes.
- Plantillas de collage con 13 diseños, a partir de archivos nuevos o de los clips del proyecto, editables en directo.
- Recorte de fotos y vídeos a pantalla completa, con proporción libre o fija y esquinas redondeadas.
- Formatos 9:16, 16:9, 1:1, 4:5 y más, con fondo desenfocado o de color.
- Deshacer y rehacer.

### Movimiento y efectos
- Velocidad de 0,1x a 10x y curvas de velocidad.
- Invertir clips, keyframes de posición, tamaño, giro, opacidad, filtros y volumen, y estabilización en el dispositivo.
- Animaciones de entrada, salida y en bucle, y 12 transiciones.
- 15 filtros, ajustes de color y 13 efectos animados.

### Texto, subtítulos y audio
- Textos con 12 fuentes, estilos y plantillas animadas; más de 70 stickers.
- Subtítulos automáticos con Whisper en el dispositivo, en 7 idiomas, con selector de modelos para móvil y PC y estilos tipo karaoke.
- Música, voz en off y efectos de sonido; volumen hasta el 200 % y fundidos.
- Quitar silencios y muletillas, y cambiador de voz.

### Exportar
- MP4 de 480p a 4K, de 24 a 60 fps, con WebCodecs y codificador AAC de respaldo.

### Ordenador
- Diseño de escritorio con panel de propiedades, ratón y atajos de teclado, sin cambiar la versión del iPhone.
- Importación rápida de muchos vídeos: el proyecto se abre al momento y los clips aparecen según se importan.

### Claude
- Servidor MCP para que Claude edite en directo el proyecto abierto ([mcp/README.md](mcp/README.md)).

### Proyecto
- README con demostración, guía de contribución, plantillas de incidencias e integración continua en GitHub Actions.

[Sin publicar]: https://github.com/Oscarggs05/i-cut/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Oscarggs05/i-cut/releases/tag/v0.1.0
