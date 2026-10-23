# Local Whisper Dictation v6.6

Fixes dictionary initialization when opening index.html directly from a desktop file:// URL in Chrome. The application formerly used a module script, which Chromium blocks for local files due to origin/CORS restrictions. Now it uses a classic script (while retaining a dynamic import for the model runtime only when transcription is requested).

Default: Coding Mode on, Whisper Small English. All settings, custom dictionaries and command profiles retain their storage key.

If the new page still says Loading command dictionary, check the browser console for a JavaScript exception. For stable microphone permissions, HTTPS hosting is recommended.
