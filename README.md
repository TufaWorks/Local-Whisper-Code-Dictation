# Local Whisper Dictation v6.4

Static HTML/JavaScript application. Open index.html or serve on GitHub Pages/localhost.

## Dictionary display repair
- Recover default commands when saved dictionary is missing, invalid, or empty.
- Show a count of loaded commands, and retry rendering when the disclosure is opened.
- Continue to support editing, adding, removing, importing, exporting, and restoring commands.
- Keep the same localStorage key so existing nonempty user dictionaries survive.

The existing microphone, recognition models, Coding Mode, and formatting features are otherwise unchanged.

## Testing
The JavaScript module passed `node --check`. Browser end-to-end execution was blocked in the test environment and needs user testing.
