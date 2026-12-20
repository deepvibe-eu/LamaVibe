> Machine-translated from [README.md](README.md) into Español — corrections welcome.

# LamaVibe

<div align="center">
  <img src="packages/desktop/build/README-images/LamaVibe_ru.png" alt="Captura de pantalla de LamaVibe" width="auto" />
</div>

<p align="center">
  <a href="https://deepvibe.eu/lamavibe">lamavibe.eu</a>
</p>

LamaVibe es la **compilación para Ollama** de la familia *Vibe* — una aplicación independiente y local-first construida sobre el motor de código abierto ZCode (Apache-2.0), centrada en un único proveedor: **Ollama (modelos locales)**. Comenzó como un fork de ZCode y desde entonces ha crecido hasta convertirse en su propio espacio de trabajo enfocado: un modelo, un espacio de trabajo, un socio — no un agente.

La familia *Vibe* distribuye una aplicación enfocada por proveedor — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) y TwinVibe (Gemini) — cada una con su propia personalidad, directorio de datos, base de datos de sesiones y flujo de trabajo. Las aplicaciones conviven **junto a** ZCode: ZCode para el flujo de trabajo multiproveedor, las aplicaciones Vibe para un modelo, un espacio de trabajo, un socio.

## Aspectos destacados

- **Identidad y datos propios:** personalidad, directorio de datos y base de datos de sesiones separados por cada aplicación Vibe — sin chats, tareas ni credenciales compartidos con aplicaciones hermanas.
- **Muévete sin perder el historial:** vuelve a vincular una carpeta de espacio de trabajo o mueve una sola tarea entre proyectos; las sesiones, tareas, grupos, automatizaciones, estado de archivo y memoria del proyecto se mantienen intactos.
- **Vista de archivo:** archiva tareas y restáuralas desde la vista de Archivo.
- **Compatible con la automatización:** las tareas programadas creadas sin un hilo de destino se vinculan a su primer hilo y lo reutilizan.
- **Interfaz pulida:** fuentes Ubuntu, JetBrains Mono, Noto CJK y Noto Color Emoji incluidas; selector de emojis en el compositor (`Shift+Alt+E`); seis idiomas de interfaz.

## Descargas

Los instaladores para macOS, Windows y Linux se publican en [Releases](../../releases). El actualizador integrado comprueba este repositorio.

## Compilación desde el código fuente

Requiere Git, Node.js **24.14.0** y pnpm **10.33.2** (consulta `mise.toml`).

```bash
pnpm bootstrap
# run the LamaVibe flavor in dev
pnpm dev:desktop:lama
# package (LamaVibe flavor)
ZCODE_LAMA_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Uso de modelos locales

LamaVibe se comunica con tu servidor local de [Ollama](https://ollama.com) en `http://localhost:11434/v1`. El proveedor integrado **Ollama (Local)** **no necesita clave de API**.

1. Asegúrate de que Ollama esté en ejecución y de que tengas al menos un modelo de chat, p. ej. `ollama pull qwen2.5-coder:7b`.
2. Abre **Ajustes → Proveedores de modelos → Ollama (Local) → Añadir modelo**.
3. Haz clic en **Cargar modelos** para listar los modelos instalados en tu máquina y elige uno (o escribe el ID del modelo).
4. Mantén el formato de API en **Compatible con OpenAI (chat completions)**.

**Llamadas a herramientas:** En *Avanzado → Capacidades* encontrarás un interruptor de **Llamadas a herramientas**. Está **desactivado de forma predeterminada para proveedores locales**, porque la mayoría de los modelos locales no admiten llamadas a funciones o las exponen de forma diferente. Actívalo solo si tu modelo realmente admite llamadas a herramientas de Ollama — de lo contrario, Ollama rechazará la solicitud con HTTP 400 `does not support tools`. Para chat simple, déjalo desactivado.

**Los modelos de embeddings** como `nomic-embed-*` están pensados para la memoria y la búsqueda semántica (embeddings), no para chatear — elige un modelo de chat para un hilo.

## Licencia y atribución

Construido sobre ZCode (Apache-2.0); la licencia y el NOTICE se conservan. LamaVibe es un proyecto independiente y no está afiliado a ZCode/Z.ai ni a Ollama. Ollama es una marca registrada de su propietario; el logotipo se utiliza con el permiso del operador.
