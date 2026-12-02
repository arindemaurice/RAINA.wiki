# Cross-Platform Compatibility

| Feature | Windows 10/11 | macOS 13+ | Linux | Android 8+ | iOS 16+ |
|---|---|---|---|---|---|
| Floating Animated Robot | Transparent Win32 | Cocoa `systemTransparent` | X11/Wayland | `54dp` Overlay Mini-Icon | Standalone App |
| Offline Local AI | `llama-server.exe` GGUF | `llama-server` GGUF | `llama-server` GGUF | On-Device + Standalone | Standalone + PC Sync |
| Hands-Free Wake Word | `"Hello RAINA"` | `"Hello RAINA"` | `"Hello RAINA"` | Voice / Tap | `SFSpeechRecognizer` |
| Multi-User Isolation | SQLite `user_profiles` | SQLite `user_profiles` | SQLite `user_profiles` | SQLite `user_profiles` | Local Storage |
| Offline TTS | SAPI SSML + Piper | `say` + Piper | `spd-say`/`espeak-ng` + Piper | Android TTS | `AVSpeechSynthesizer` |
