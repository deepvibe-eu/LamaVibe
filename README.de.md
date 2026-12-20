> Machine-translated from [README.md](README.md) into Deutsch — corrections welcome.

# LamaVibe

<div align="center">
  <img src="packages/desktop/build/README-images/LamaVibe_ru.png" alt="LamaVibe screenshot" width="auto" />
</div>

<p align="center">
  <a href="https://deepvibe.eu/lamavibe">lamavibe.eu</a>
</p>

LamaVibe ist der **Ollama-Build** der *Vibe*-Familie — eine unabhängige, Local-First-App, die auf der Open-Source-Engine ZCode (Apache-2.0) basiert und sich auf einen einzigen Anbieter konzentriert: **Ollama (lokale Modelle)**. Sie begann als Fork von ZCode und hat sich seitdem zu einem eigenen fokussierten Arbeitsbereich entwickelt: ein Modell, ein Arbeitsbereich, ein Partner — kein Agent.

Die *Vibe*-Familie liefert eine fokussierte App pro Anbieter — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) und TwinVibe (Gemini) — jede mit eigener Persona, eigenem Datenverzeichnis, eigener Sitzungsdatenbank und eigenem Workflow. Die Apps existieren **neben** ZCode: ZCode für den Multi-Provider-Workflow, die Vibe-Apps für ein Modell, einen Arbeitsbereich, einen Partner.

## Highlights

- **Eigene Identität und eigene Daten:** separate Persona, eigenes Datenverzeichnis und eigene Sitzungsdatenbank pro Vibe-App — keine gemeinsamen Chats, Aufgaben oder Zugangsdaten mit Schwester-Apps.
- **Umziehen ohne Verlust der Historie:** einen Arbeitsbereichsordner neu verknüpfen oder eine einzelne Aufgabe zwischen Projekten verschieben; Sitzungen, Aufgaben, Gruppen, Automatisierungen, Archivstatus und Projektgedächtnis bleiben erhalten.
- **Archivansicht:** Aufgaben archivieren und aus der Archivansicht wiederherstellen.
- **Automatisierungsfreundlich:** geplante Aufgaben, die ohne Ziel-Thread erstellt werden, binden sich an ihren ersten Thread und verwenden ihn weiter.
- **Ausgearbeitete UI:** mitgelieferte Schriftarten Ubuntu, JetBrains Mono, Noto CJK und Noto Color Emoji; Emoji-Auswahl im Composer (`Shift+Alt+E`); sechs UI-Sprachen.

## Downloads

Installationsprogramme für macOS, Windows und Linux werden unter [Releases](../../releases) veröffentlicht. Der integrierte Updater prüft dieses Repository.

## Aus dem Quellcode bauen

Erfordert Git, Node.js **24.14.0** und pnpm **10.33.2** (siehe `mise.toml`).

```bash
pnpm bootstrap
# run the LamaVibe flavor in dev
pnpm dev:desktop:lama
# package (LamaVibe flavor)
ZCODE_LAMA_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Lokale Modelle verwenden

LamaVibe kommuniziert mit deinem lokalen [Ollama](https://ollama.com)-Server unter `http://localhost:11434/v1`. Der integrierte Anbieter **Ollama (Local)** benötigt **keinen API-Schlüssel**.

1. Stelle sicher, dass Ollama läuft und du mindestens ein Chat-Modell hast, z. B. `ollama pull qwen2.5-coder:7b`.
2. Öffne **Einstellungen → Modellanbieter → Ollama (Local) → Modell hinzufügen**.
3. Klicke auf **Modelle laden**, um die auf deinem Rechner installierten Modelle aufzulisten und eines auszuwählen (oder gib die Modell-ID ein).
4. Belasse das API-Format bei **OpenAI-kompatibel (Chat Completions)**.

**Tool-Aufrufe:** Unter *Erweitert → Fähigkeiten* findest du einen Schalter für **Tool-Aufrufe**. Er ist **für lokale Anbieter standardmäßig ausgeschaltet**, da die meisten lokalen Modelle entweder keine Funktionsaufrufe unterstützen oder sie anders bereitstellen. Schalte ihn nur ein, wenn dein Modell wirklich Ollama-Tool-Aufrufe unterstützt — andernfalls lehnt Ollama die Anfrage mit HTTP 400 `does not support tools` ab. Für einfache Chats lass ihn ausgeschaltet.

**Embedding-Modelle** wie `nomic-embed-*` sind für Gedächtnis und semantische Suche (Embeddings) gedacht, nicht für Chats — wähle für einen Thread ein Chat-Modell.

## Lizenz & Namensnennung

Basiert auf ZCode (Apache-2.0); Lizenz und NOTICE bleiben erhalten. LamaVibe ist ein unabhängiges Projekt und steht in keiner Verbindung zu ZCode/Z.ai oder Ollama. Ollama ist eine Marke ihres Eigentümers; das Logo wird mit Erlaubnis des Betreibers verwendet.
