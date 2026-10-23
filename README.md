# Local Whisper Dictation v6.7

Based on v6.6. In Coding Mode, suppress Whisper-inserted sentence-ending periods (including after numbers and command phrases), preserving decimal points such as 3.14, and punctuation inside quoted strings. Spoken `period`/`dot` remain explicit commands. Adds `write brace` -> `}` as a default and backward-compatible alias for previously saved command dictionaries. Normal Mode and raw transcription remain untouched.

Defaults: Coding Mode enabled, Whisper Small English. The command dictionary is still editable and supports JSON import/export.
