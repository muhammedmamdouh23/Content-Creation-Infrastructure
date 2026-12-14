# Content-Creation-Infrastructure

One repository for the whole content pipeline: ideas, research, scripting, voice, images and video. Every tool here is free and open source (MIT, Apache-2.0 or GPL). No paid tools, no subscriptions, no trials that expire.

The main guide is in Arabic (`README.md`). This file is the English summary.

---

## What is inside

| Folder | What it covers |
|---|---|
| `Scripts/` | Idea generation, research, scriptwriting (local LLMs) |
| `Audio/` | Text to speech, noise removal, transcription |
| `Visuals/` | Image generation, background removal, image processing |
| `Video_Automation/` | Programmatic editing, subtitles, translation, export |
| `workflows/` | Ready step-by-step production lines |
| `templates/` | Brief, script, storyboard, prompts, checklists, ready commands |
| `docs/` | Tool catalogue with licences and release dates, licence explainer |

## How the tools fit together

```
Idea and script  ->  Scripts/     (Ollama, llama.cpp)
Voice            ->  Audio/       (Piper, DeepFilterNet)
Images           ->  Visuals/     (ComfyUI or Diffusers, rembg, Pillow)
Video            ->  Video_Automation/  (FFmpeg, MoviePy)
```

Each stage hands its output to the next one: a script becomes audio, audio and images become a video, the video gets subtitles and two exports (16:9 and 9:16).

## Tools

22 tools, all verified on 14 December 2026: repository live, licence recorded, last release date noted. Full table with links and star counts in `docs/tool-catalog.md`.

| Tool | Folder | Licence | Last release |
|---|---|---|---|
| Ollama | Scripts | MIT | v0.40.22 |
| llama.cpp | Scripts | MIT | v1.1.1 |
| Transformers | Scripts | Apache-2.0 | v5.27.1 |
| text-generation-webui | Scripts | AGPL-3.0 | v4.9 |
| LangChain | Scripts | MIT | core 1.9.4 |
| Whisper | Audio | MIT | v20250625 |
| faster-whisper | Audio | MIT | v1.2.1 |
| whisper.cpp | Audio | MIT | v1.9.6 |
| Piper | Audio | GPL-3.0 | v1.9.1 |
| DeepFilterNet | Audio | MIT or Apache-2.0 | v0.5.6 |
| eSpeak NG | Audio | GPL-3.0 | 1.52.0 |
| ComfyUI | Visuals | GPL-3.0 | v0.48.0 |
| Diffusers | Visuals | Apache-2.0 | v0.43.0 |
| rembg | Visuals | MIT | v2.0.92 |
| backgroundremover | Visuals | MIT | v0.4.5 |
| Pillow | Visuals | HPND (MIT-CMU) | 13.0.0 |
| OpenCV | Visuals | Apache-2.0 | 5.1.0 |
| FFmpeg | Video_Automation | LGPL-2.1+ / GPL | 9.1 |
| MoviePy | Video_Automation | MIT | v2.2.1 |
| LosslessCut | Video_Automation | GPL-2.0 | v3.70.2 |
| pyVideoTrans | Video_Automation | GPL-3.0 | v4.21 |
| Subtitle Edit | Video_Automation | MIT | v5.4.0 |

## The operating protocol

Any new content request starts here: fill `templates/project-brief.md`, pick a workflow from `workflows/`, run the tools in order, use the ready commands in `templates/commands/`, and save every output to a file. Details in `AGENT-PROTOCOL.md`.

## Licence

MIT for the contents of this repository. Each tool keeps its own licence; see `docs/licences.md`.
