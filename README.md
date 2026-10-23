# Browser Whisper Dictation v5.2 — macOS audio diagnostics

This retains the working v5.1 Whisper recognition, Coding Mode, saved editable dictionary, fuzzy matching, and import/export.

New: Play recording (listen to the browser's actual microphone capture), browser audio playback controls, and decoded-audio length, RMS and peak measurements shown after Transcribe. An almost silent recording is flagged rather than fed to Whisper, where hallucinated words such as “you” can appear.

Troubleshooting: In macOS Chrome, record a sentence and press Stop > Play recording. If audio is inaudible, choose the intended microphone in Chrome Site Settings and macOS System Settings > Sound > Input. If audio sounds correct, select Whisper Base English and Processing > CPU only, and transcribe the same recording. Compare with Safari.

All speech inference stays in the browser. Model and Javascript files are loaded over the network when needed. Microphone preview is a temporary in-browser blob URL, not an upload.
