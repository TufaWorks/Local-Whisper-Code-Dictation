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

## Fuzzy command matching (v4)

Coding Mode now supports a configurable local Levenshtein-distance fallback, enabled at 90% similarity by default, with ambiguity rejection enabled. Exact matches always take precedence. Fuzzy matching never updates the original recognized speech; converted output is in a separate editable field.

Open **Customize coding commands** to enable/disable fuzzy matching, set the threshold (70–100%), or control ambiguity rejection. Settings persist in this browser. Edit the command dictionary for reliable custom aliases. Export JSON for dictionary backup; fuzzy preferences are saved locally, not included in the dictionary JSON.

Short command phrases under five characters are exact-only. Open/close, less/greater, left/right, plus/minus and similar opposing words are guarded against fuzzy substitution. When a fuzzy substitution occurs, the app reports the original and matched command in its status area.

Note: These safeguards do not guarantee that every conversion is correct. Users should inspect code before running it.


## Version 5: More recognition models

Added selectable English Whisper Small (244M), Distil-Small English, Medium English (769M), multilingual Small, and experimental Large v3 Turbo (809M). Existing Tiny/Base choices remain. All use the same Transformers.js v3 pipeline and preserve the speech-to-code dictionary, fuzzy matching, original transcript, and clipboard behavior.

Recommended: **Whisper Small English** via **Automatic (GPU first; CPU fallback)**. Larger models need significantly more download space, RAM, and GPU resources. A model being listed does not guarantee it will initialize on a particular browser/device. Parakeet is **not** added because its parakeet.js runtime requires a distinct integration; no nonfunctional placeholder is included.

## v5.1 macOS Safari fix

- Renamed the Append checkbox element to `append-output` and updated its JavaScript reference.
- Coding output checks whether the checkbox exists before reading its state.
- If code conversion fails after successful speech recognition, the original transcript is retained and the interface distinguishes conversion from transcription errors.
- For Chrome on macOS, try Processing → CPU only (WASM) if WebGPU fails. Use a stable HTTPS URL or localhost, and allow microphone permission.
