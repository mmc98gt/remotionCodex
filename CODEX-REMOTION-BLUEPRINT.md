# Codex + Remotion Blueprint

Guia practica para convertir un guion en escenas de motion graphics con Codex y Remotion.

## 1. Preparar Codex Y Node.js

Necesitas:

1. Codex Desktop.
2. Node.js LTS.
3. Un proyecto Remotion.
4. Opcional: el plugin Browser de Codex para abrir y revisar Remotion Studio dentro de la aplicacion.

No necesitas Claude Desktop, Git Bash como requisito especifico de Claude Code ni la extension Chrome de Claude.

## 2. Crear O Abrir El Proyecto Remotion

Para un proyecto nuevo:

```powershell
npx create-video@latest --yes --blank --no-tailwind mi-video
Set-Location .\mi-video
```

Para un proyecto existente, abre su raiz y comprueba los scripts disponibles:

```powershell
npm install
npm run
```

Inicia Remotion Studio:

```powershell
npx remotion studio
```

Cuando Studio muestre la URL local, pide a Codex abrirla con el plugin Browser si esta disponible.

## 3. Activar Las Reglas Del Proyecto

Copia a la raiz de tu proyecto:

```text
AGENTS.md
Resources/
```

`AGENTS.md` hace que Codex cargue las cuatro reglas creativas al trabajar en escenas Remotion:

1. estilo de texto;
2. composicion visual;
3. revisiones versionadas;
4. creative unlock.

`Resources/revision-prompts.md` no se carga permanentemente. Se consulta solo cuando necesitas una revision de layout, chroma key o insercion de imagenes.

## 4. Organizar Archivos

Usa esta estructura:

```text
project-root/
|-- AGENTS.md
|-- Resources/
|-- inputs/
|   `-- script.md
|-- public/
|   `-- assets/
|       |-- fonts/
|       |-- images/
|       |-- audio/
|       `-- video/
|-- src/
`-- out/
```

En Remotion, carga archivos publicos con:

```tsx
import {staticFile} from 'remotion';

const image = staticFile('assets/images/example.png');
```

## 5. Convertir El Guion En Un Plan De Escenas

Guarda tu guion como `inputs/script.md` o `inputs/script.txt`.

Prompt recomendado:

```text
Usa $codex-remotion-director. Lee inputs/script.md y redacta un plan de escenas para todo el guion. Para cada escena indica: numero, fragmento del guion, objetivo visual, metafora o sistema grafico, texto minimo en pantalla, duracion aproximada y punto de entrada/salida.
```

El plan debe traducir significado a visuales. No debe convertir el guion en subtitulos animados.

## 6. Construir En Lotes

Trabaja en lotes de cinco escenas para mantener variedad y controlar la calidad.

Primer lote:

```text
Usa $codex-remotion-director. Construye las primeras cinco escenas. Aplica creative unlock y declara antes la direccion elegida con este formato:

Creative direction locked: <nombre>.
Think <descripcion visual breve>.
```

Siguiente lote:

```text
Para las siguientes cinco escenas, cambia la direccion creativa. Usa una opcion nueva, declara la eleccion y genera el siguiente lote.
```

Puedes mantener una direccion para todo el video si la pieza exige consistencia.

## 7. Previsualizar Y Verificar

Despues de cambios visuales relevantes:

```powershell
npx remotion still <composition-id> out/preview.png --frame=30 --scale=0.25
```

Para revisar el movimiento, usa Studio. Antes de renderizar muchas escenas, valida al menos un fotograma representativo de cada lote.

## 8. Renderizar Escenas

Lista o inspecciona las composiciones definidas en el proyecto y renderiza cada escena a un archivo distinto:

```powershell
npx remotion render <composition-id> out/scene-01-title.mp4
```

La resolucion depende del `width` y `height` definidos en cada `<Composition>`. Decide antes si el proyecto sera horizontal, vertical, 1080p o 4K.

## 9. Montar En El Editor

El flujo funciona con DaVinci Resolve, Premiere Pro o Final Cut:

1. Coloca la voz o face cam en la linea de tiempo.
2. Marca el punto de entrada de cada escena.
3. Arrastra cada MP4 renderizado sobre su marcador.
4. Ajusta duracion y transiciones.
5. Añade efectos de sonido y musica cuando aporten ritmo.

## 10. Revisar Sin Perder Versiones

Toda revision genera una composicion nueva:

```text
Scene13AttentionReset
Scene13V2AttentionReset
Scene13V3AttentionReset
```

Prompt:

```text
Usa $codex-remotion-director. Crea una V2 de Scene 13 para ocupar solo el 35% izquierdo y dejar el resto libre para webcam. Conserva la version original.
```

## 11. Preparar Fondo Transparente Mediante Chroma Key

Consulta `Resources/revision-prompts.md` y crea una nueva version con fondo `#00FF00`. No uses verde en el foreground. Evita transparencia parcial para conseguir bordes limpios con el keyer del editor.

## 12. Insertar Imagenes

Guarda imagenes en:

```text
public/assets/images/
```

Prompt:

```text
Usa $codex-remotion-director. Crea la siguiente version de Scene 13. Sustituye los placeholders del telefono por una imagen distinta en cada slide. Carga los archivos desde public/assets/images/ mediante staticFile(). Conserva la version previa.
```

## 13. Recapitulacion

Flujo por proyecto:

1. Instalar la skill global una vez.
2. Copiar `AGENTS.md` y `Resources/`.
3. Añadir el guion a `inputs/`.
4. Planificar escenas.
5. Construir lotes de cinco con direccion creativa explicita.
6. Verificar fotogramas y movimiento.
7. Renderizar cada composicion a `out/`.
8. Crear versiones nuevas para cualquier revision.
9. Integrar los MP4 en tu editor.

