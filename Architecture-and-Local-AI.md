# Architecture and Local AI

![RAINA Architecture](images/raina_architecture_visual.jpg)

## Core Stack
- **Local LLM Engine (`ai/` + `system_bridge.py`):** Warm loopback `llama-server.exe` (`127.0.0.1` only) with GGUF auto-discovery (`models/installed/*.gguf` and `~/.ollama/models` blobs).
- **Offline Speech & Wake Word (`voice_engine.py`):** Local `faster-whisper` (`tiny.en`, `int8` CPU) + persistent `16 kHz` `PersistentAudioCaptureHub` + OS-native SSML TTS (`System.Speech` / `say` / `espeak-ng` / `Piper`).
- **Multi-User Isolated SQLite (`database_store.py`):**
  - Independent `user_profiles` table (`default` = neutral `Guest`, never assumes everyone is Maurice).
  - Strict `user_id` isolation across `memories`, `messages`, and `notes`.
  - Adaptive per-user style learning (`humour_score`, `formality_score`, `verbosity_score`, `interests`, `expressions`).
  - Live user corrections (`"Correction: …"`, `"Forget that I …"`).
- **Rust Autonomous Core (`core/`, `hardware/`, `platform/`):** Verified multi-step agent, hardware telemetry, and offline BM25 RAG.
