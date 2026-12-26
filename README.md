# Local Whisper Code Dictation

A browser-based speech-to-text and voice-programming tool designed to make coding more accessible, including for students who find keyboard input difficult.

- Local Whisper inference in the browser; no application backend, account, API key, ads or analytics.
- Coding Mode converts spoken commands into code symbols, keywords and formatting.
- Customizable command dictionaries, fuzzy matching, JSON import/export and voice editing support individual speech patterns.
- Normal dictation, editable raw transcripts and microphone diagnostics are also available.

## Getting started

Open `index.html` in a supported browser, preferably through HTTPS or localhost. Allow microphone access, select a Whisper model (Small English is the default), record and transcribe. The first use downloads the runtime and model weights; transcription runs locally.

## Current version

### Local Whisper Dictation v6.8 — Brightspace / D2L compatibility

- Based on the working v6.7 standalone source, not the D2L-exported HTML (which has extra D2L scripts).
- D2L removed the `id` attribute from the **Clear output** button in the supplied exported page. The old JS did `$('clear').addEventListener(...)`, throwing and preventing dictionary initialization. v6.8 finds this button by text as a fallback and tolerates its absence.
- The v6.7 punctuation/brace fixes and all other controls remain.
- For D2L: most reliably host this `index.html` on HTTPS (e.g. GitHub Pages) and link/open in new tab; alternatively embed that hosted page in an iframe if the D2L administrator allows it. Directly pasting full HTML+JS into D2L's editor may sanitize scripts or IDs and can prevent microphone/clipboard permissions.
- Runtime model and weights load from external CDN/HuggingFace on first use; inference is local.
