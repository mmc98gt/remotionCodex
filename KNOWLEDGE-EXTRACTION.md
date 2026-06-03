# Extraccion De Conocimiento Y Principios

Este documento resume el conocimiento util extraido de los DOCX, las tres variantes de Antigravity, su README e imagen de benchmark, el PDF de 14 paginas y la transcripcion del tutorial.

## Principios Creativos

### Traducir Significado, No Repetir Texto

- El guion aporta significado y voz.
- Los motion graphics deben explicar visualmente la idea.
- Las frases completas en pantalla son una excepcion, no el comportamiento por defecto.
- Conviene usar metaforas, diagramas, UI, iconos, comparaciones y ritmo visual.

### Mantener Texto Minimo

- Usar titulares compactos y de alto impacto.
- Preferir etiquetas de una a cuatro palabras.
- Evitar parrafos, subtitulos decorativos y exceso de labels.
- Usar `Poppins ExtraBold` como tipografia de titular si el archivo de fuente esta disponible.

### Dar Libertad Creativa Con Limites

- Actuar como director creativo, no como generador de captions.
- Interpretar, simplificar, ampliar o dramatizar cuando mejore la claridad.
- Declarar una direccion creativa para cada lote.
- Rotar direccion cada cinco escenas cuando la variedad aporte valor.
- Mantener coherencia visual cuando el video necesite una identidad unica.

### Versionar Cada Revision

- No sobrescribir escenas existentes.
- Crear `V2`, `V3`, `V4` a partir de la ultima version.
- Conservar numero y titulo original.
- Usar IDs de composicion y archivos de salida distintos.

## Tecnicas De Produccion

### Dejar Espacio Para Webcam

- Recomponer el layout para una zona concreta: izquierda, derecha, arriba o abajo.
- No limitarse a escalar toda la escena.
- Mantener la zona opuesta vacia y bien delimitada.

### Preparar Chroma Key

- Usar fondo plano `#00FF00`.
- Evitar verde en cualquier elemento frontal.
- Eliminar variaciones del fondo: sombras, glow, textura, niebla o vignette.
- Mantener foreground opaco, contrastado y con bordes limpios.

### Insertar Imagenes

- Reunir o generar imagenes externamente.
- Guardarlas en `public/assets/images/`.
- Cargarlas en Remotion con `staticFile()`.
- Sustituir placeholders de telefono, tarjetas o thumbnails de forma intencional.

## Flujo Operativo

1. Preparar proyecto Remotion.
2. Cargar reglas de proyecto.
3. Guardar el guion en `inputs/`.
4. Planificar escenas para el guion completo.
5. Construir en lotes de cinco.
6. Verificar stills representativos y playback.
7. Renderizar cada composicion a `out/`.
8. Montar MP4s en el editor de video.
9. Crear nuevas versiones para revisiones.

## Ideas De Antigravity Conservadas

- Evitar contexto innecesario.
- Usar lecturas dirigidas y ediciones acotadas.
- Crear artefactos Markdown cuando la informacion extensa deba persistir.
- Verificar antes de declarar una tarea terminada.
- Separar instrucciones globales de referencias cargadas bajo demanda.

## Ideas De Antigravity Adaptadas O Descartadas

- No se copian nombres de herramientas propios de Claude Code: Codex usa sus herramientas disponibles.
- No se prohibe toda lectura mediante terminal: Codex puede usar comandos dirigidos como `rg` cuando son la herramienta adecuada.
- No se fuerza aprobacion previa para cualquier tarea grande: Codex debe completar el trabajo de forma autonoma salvo que falte una decision de riesgo.
- No se adopta el modo JSON sin conversacion: reduce claridad para trabajo colaborativo.
- No se presentan los porcentajes de ahorro de tokens del README o la captura como garantia. El material aportado no incluye una metodologia suficiente para validarlos de forma independiente.

## Cambios Especificos Para Codex

- Usar `AGENTS.md` para reglas locales del proyecto.
- Instalar skills globales bajo `$HOME\.codex\skills\`.
- Usar la skill Remotion disponible en Codex como referencia tecnica complementaria.
- Usar el plugin Browser de Codex para revisar Studio cuando este disponible.
- Usar `public/assets/` y `staticFile()` para media.
- Renderizar stills representativos antes de lotes completos.

