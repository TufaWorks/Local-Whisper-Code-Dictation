# Local Whisper Dictation v6.2

Open `index.html` through HTTPS (for example, GitHub Pages) or a localhost static server for reliable microphone permissions. Model files are downloaded on first use; inference occurs in the browser.

## v6.2 change

The Coding Mode inline voice editor now tracks automatic brace indentation and additional spoken indentation separately, rather than reformatting away manual commands. Repeated spoken `new line` / `newline` commands preserve empty lines. `indent` and `outdent` each adjust subsequent lines by one four-space level. `undo` and `delete last line` remain available. The original recognized speech remains editable.

Verified in Node.js with the reported spoken-code example and a simple brace-only example. Browser and microphone regression tests are not yet performed.

Existing dictionary and settings browser-storage keys are unchanged. The custom dictionary may be exported as JSON from the page.
