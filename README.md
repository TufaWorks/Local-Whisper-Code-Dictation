# Local Whisper Dictation v6

Open `index.html` via HTTPS (for example GitHub Pages), localhost, or an allowed local-file browser context. Chrome/Safari microphone permissions may not persist on `file://`.

This retains the v5.4 interface and speech-recognition implementation, and adds optional:

- Programming keyword normalization (`If` → `if`) outside quoted strings
- Conservative code formatting, quote padding cleanup, and brace indentation
- Whole-utterance voice edits: `undo`, `delete last line`, `indent`, `outdent`
- Protected speech spans: `identifier NAME end identifier` and `literal WORDS end literal` bypass dictionary matching (the normal formatter and keyword normalization may still apply)
- Default alias `left phrase` → `{` (existing customized dictionaries are not overwritten; add the alias yourself if needed)

All three feature toggles are under **Customize coding commands → Voice programming** and are saved in browser storage. The original editable recognized speech is preserved. Matching retains exact-before-fuzzy, 90% threshold, ambiguity protection, and editable rules, saved under the existing storage key. Export custom dictionary profiles before changing browsers or storage.

Limitations: formatting is heuristic, not a full JavaScript or Java parser. It may format unusual syntax imperfectly. Undo history is in-memory for this tab session. Any incoming Whisper punctuation or misrecognition must still be reviewed. Audio and transcription are local after the model/library are downloaded from external sources.

Validation: JavaScript syntax checked and basic conversion tests run. Not live-tested on macOS Safari or Chrome.
