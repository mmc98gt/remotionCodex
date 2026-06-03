# Codex Remotion Blueprint

Proyecto adaptado para crear motion graphics con Codex y Remotion. Sustituye el flujo orientado a Claude Code por:

- una plantilla `AGENTS.md` con reglas de proyecto;
- recursos creativos editables en Markdown;
- una skill instalable de Codex;
- una guia practica que reemplaza el PDF original.

El material antiguo ha sido sustituido por esta version Codex.

## Estructura

```text
project-root/
|-- AGENTS.md
|-- CODEX-REMOTION-BLUEPRINT.md
|-- KNOWLEDGE-EXTRACTION.md
|-- THIRD-PARTY-NOTICES.md
|-- Resources/
|   |-- 01-text-style.md
|   |-- 02-scene-composition.md
|   |-- 03-scene-revision-versioning.md
|   |-- 04-creative-unlock.md
|   `-- revision-prompts.md
`-- Skill/
    `-- codex-remotion-director/
        |-- SKILL.md
        |-- agents/openai.yaml
        `-- references/
            |-- project-layout.md
            `-- scene-workflow.md
```

Cada video debe vivir en su propia subcarpeta de proyecto, por ejemplo:

```text
project-root/
`-- Muleño/
    |-- package.json
    |-- tsconfig.json
    |-- src/
    |-- out/
    `-- node_modules/
```

## Instalacion Recomendada

### 1. Instalar la skill global

En PowerShell:

```powershell
$source = ".\Skill\codex-remotion-director"
$target = "$HOME\.codex\skills\codex-remotion-director"
Copy-Item -Recurse -Force $source $target
```

Reinicia Codex despues de instalarla para que aparezca en la lista de skills.

### 2. Preparar cada proyecto de video

La raiz ya incluye la plantilla compartida `AGENTS.md` y `Resources/`. Crea una subcarpeta independiente para cada video y trabaja dentro de ella. Personaliza tipografia, colores y estilo compartidos en `Resources/`. Conserva `revision-prompts.md` como biblioteca de prompts manuales: no debe cargarse como regla permanente.

### 3. Usar la skill

Ejemplos:

```text
Usa $codex-remotion-director. Lee mi guion en inputs/guion.md y propon una lista de escenas.
```

```text
Usa $codex-remotion-director. Construye las primeras cinco escenas y declara la direccion creativa elegida.
```

```text
Usa $codex-remotion-director. Crea una V2 de la escena 13 para ocupar solo el 35% izquierdo y dejar espacio para webcam.
```

## Diferencias Frente Al Material Original

- Codex usa `AGENTS.md` para instrucciones locales del proyecto.
- La skill global se instala en `$HOME\.codex\skills\codex-remotion-director`.
- No necesitas instalar Claude Desktop, la extension de Chrome de Claude ni el protocolo Antigravity original.
- Para previsualizar, inicia Remotion Studio y pide a Codex usar el plugin Browser si esta disponible.
- Los recursos Remotion deben vivir en `public/assets/` y cargarse con `staticFile()`.
- Las revisiones se implementan como composiciones versionadas, sin sobrescribir la version previa.

## Trazabilidad

Consulta `KNOWLEDGE-EXTRACTION.md` para ver los principios extraidos y las decisiones de adaptacion. `THIRD-PARTY-NOTICES.md` conserva el aviso MIT del material Antigravity usado como referencia.
