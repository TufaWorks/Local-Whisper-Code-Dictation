# Local Whisper Dictation v6.1

Open `index.html` in your browser or host it on GitHub Pages. Models and runtime require downloads on first use. Audio inference runs in the browser.

## Changes
- Recognizes `less than or equal` and `greater than or equal` in addition to their `... to` forms, including for previously saved dictionaries with the longer forms.
- Handles common `parenx` joined-word recognition as `paren x`.
- Supports `undo`, `delete last line`, `indent`, and `outdent` in the middle of a dictation, not just as a single-command transcript.
- Keeps the recognized transcript untouched. All existing models, settings, profile export/import, and diagnostics remain.

## Known limits
- Editing is applied sequentially, and complex interleavings of undo, indentation, and nested braces may still require manual correction.
- Importing a personalized dictionary replaces existing custom entries; export your profile before replacing it.
- Browser recording and inference have not been retested in this environment.
