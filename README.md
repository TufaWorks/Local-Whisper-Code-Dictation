# Local Whisper Dictation v6.8 — Brightspace / D2L compatibility

- Based on the working v6.7 standalone source, not the D2L-exported HTML (which has extra D2L scripts).
- D2L removed the `id` attribute from the **Clear output** button in the supplied exported page. The old JS did `$('clear').addEventListener(...)`, throwing and preventing dictionary initialization. v6.8 finds this button by text as a fallback and tolerates its absence.
- The v6.7 punctuation/brace fixes and all other controls remain.
- For D2L: most reliably host this `index.html` on HTTPS (e.g. GitHub Pages) and link/open in new tab; alternatively embed that hosted page in an iframe if the D2L administrator allows it. Directly pasting full HTML+JS into D2L's editor may sanitize scripts or IDs and can prevent microphone/clipboard permissions.
- Runtime model and weights load from external CDN/HuggingFace on first use; inference is local.
