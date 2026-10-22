# Local Whisper Dictation — Coding Mode

Static browser-based microphone dictation using Transformers.js v3.8.1 and local Whisper inference. No transcription backend or API key. JavaScript and model weights are downloaded from external CDNs/model repositories on first use.

## Usage
1. Open `index.html` from a secure website (GitHub Pages or localhost are recommended for persistent microphone permissions).
2. Press **Start recording**, speak, then press **Transcribe** (this also stops recording).
3. Toggle **Coding Mode** to translate recognized phrases into code using an exact, deterministic, user-editable command dictionary.
4. Correct recognition errors in **Recognized speech**, and click **Convert speech to output** to regenerate. Output is editable, and **Copy text** copies the output.
5. Enable **Append new output rather than replace** for multiple recordings (a newline is inserted between recordings).
6. Expand **Customize coding commands** to change any spoken phrase or insertion. Changes are automatically saved in browser localStorage for this origin/browser profile. **Export JSON** for portable profiles and **Import JSON** to restore one. Reload is not needed.

Example: `if open paren x less than five close paren open brace new line close brace` maps to `if ( x < 5 ) {\n}` (spacing can be edited in output). To get exact formatting, customize dictionary commands or edit output. The parser does not generate logic or infer intent.

## Privacy and accessibility
The page doesn't upload recordings or transcripts to an application server. Browser permissions are required for microphone capture, and external hosting/CDNs can observe normal download requests. Exported JSON files contain only the command dictionary. For physical accessibility, all actions are regular keyboard-focusable buttons and inputs; there are no drag controls.

## Limitations
Whisper is a natural language model and can mishear symbols, variable names, or dictated phrases. Rules operate on **recognized text**, not directly on audio, and use case-insensitive whole-phrase matching. The parser is intentionally predictable rather than a full Java/JavaScript formatter. It does not protect an arbitrary unspoken quoted string from replacements if the opening/closing quote were not recognized as an explicit dictionary command.

To host: upload `index.html` to a GitHub repository and enable GitHub Pages under Settings → Pages, or run `python -m http.server 8000` in the project folder and visit `http://localhost:8000`.
