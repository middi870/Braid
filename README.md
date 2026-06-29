# Braid

**Modular, AI-powered video production workflow engine.**

Braid takes a script (or a topic for LLM generation), breaks it into scenes, generates images, narration audio, background music, and captions, then composes a finished MP4 video. It ships with a Python CLI, a FastAPI backend, and a React + TypeScript frontend.

---

## Status

The implementation is currently **private** while I decide whether to release Braid as open source or continue developing it as a hosted product.

This public repository contains the **architecture, design, and project overview** — the full source code is not included here.

---

## Screenshots

| | |
|---|---|
| ![Landing Page](images/1.png) | ![Timeline Editor — Top](images/2.png) |
| *Landing page — project creation, demo import, and feature overview.* | *Timeline editor top — mode selector and settings panel.* |
| ![Timeline Editor — Scenes](images/3.png) | ![Timeline Editor — Scene Cards](images/4.png) |
| *Timeline with scene cards — image, audio, and narration blocks.* | *Scene cards expanded — media previews and editing controls.* |
| ![Timeline Editor — Editing](images/5.png) | ![Timeline Editor — Audio](images/6.png) |
| *Editing a scene — narration textarea and asset management.* | *Audio block — playback, regenerate, and upload controls.* |
| ![Timeline Editor — Generate](images/7.png) | ![Timeline Editor — Full View](images/8.png) |
| *Generate bar — resource generation and video output.* | *Full timeline editor — complete project overview.* |

---

## Architecture

```
braid/              Core engine (Python)
  core/             DAG workflow engine (Node, Workflow, Cache)
  providers/        Abstract provider system (LLM, TTS, Image, Music, Video)
  rendering/        Video composition (FFmpeg, captions, motion effects)
  workflows/        Pipeline definition (9-node DAG for video production)
  project/          Project CRUD and persistence
  assets/           Asset vault management
  images/           Wikimedia image search
  utils/            Text and audio helpers
  cli/              Command-line interface (7 commands)

backend/            FastAPI server (~20 REST endpoints)
frontend/           React + TypeScript + Vite UI
```

### Pipeline

The video production pipeline is modeled as a directed acyclic graph (DAG) with 9 stages:

1. **Script** — Load from file or generate via LLM
2. **ScenePlan** — Parse script into structured scenes
3. **ImageGen** — Generate per-scene images (local → web → fallback)
4. **Narration** — Text-to-speech per scene
5. **Music** — Background music generation
6. **Subtitles** — Styled caption generation (ASS format)
7. **Timeline** — Scene metadata assembly
8. **Render** — FFmpeg-based video composition
9. **Thumbnail** — Preview thumbnail

### UI Modes

- **AI** — Topic input, full auto-generation
- **Manual** — Script file import, full manual control
- **Hybrid** (default) — Mix of both

---

## Tech Stack

| Layer | Technology |
|---|---|
| Engine | Python 3.12+, Hatchling |
| Backend | FastAPI, Pydantic |
| Frontend | React 19, TypeScript 6, Vite 8 |
| Rendering | FFmpeg |
| LLM | Ollama (local) |
| TTS | Piper (local neural), sine-wave fallback |
| Image Gen | PIL, picsum, Wikimedia Commons |
| Music | Algorithmic chord-based generation |

---

## Prerequisites

- Python 3.12+
- Node.js (for frontend)
- [FFmpeg](https://ffmpeg.org/) (required for rendering)
- [Ollama](https://ollama.ai/) (optional, for LLM features)
- [Piper](https://github.com/rhasspy/piper) (optional, for neural TTS)

---

## License

MIT — see [LICENSE](LICENSE) for details.
