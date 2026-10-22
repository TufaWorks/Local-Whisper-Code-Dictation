# Local Whisper Dictation

A static, single-page microphone → transcription → clipboard application. No Windows software installation required.

## Deploy to GitHub Pages

1. Create a public GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
4. Open the published `https://<username>.github.io/<repository>/` site in Chrome or Edge.
5. Click **Start recording** → allow microphone → **Stop** → **Transcribe** → **Copy text**.

## Serve locally

Microphone recording generally requires a secure context. `file://` may behave inconsistently; use localhost instead:

```bash
cd browser-whisper
python -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Edge. This starts a local file server, **not** an inference server; transcription runs within the browser.

## Privacy and dependencies

- Mic audio is recorded in browser memory, converted to 16-kHz mono, and passed as a Float32Array to the in-browser Whisper model.
- Code does not upload audio or transcript, and has no analytics, advertisements or API backend.
- The page loads Transformers.js v3.8.1 from jsDelivr and downloads model weights / runtimes from Hugging Face and related CDNs. Initial use needs internet access; subsequent operation depends on the browser's cache.
- This is not a fully offline self-contained file, and the external code/CDNs are dependencies. For higher assurance, vendor the dependencies and model files, or deploy behind a restrictive CSP after testing.
- Models: `onnx-community/whisper-tiny.en`, `onnx-community/whisper-base.en`, `onnx-community/whisper-tiny`.
- GPU is attempted first in Automatic mode; CPU/WASM fallback is provided. If GPU is unstable, choose CPU only.
- This has been statically checked, but not end-to-end tested in a live browser with microphone / GPU in this environment.

## Recording workflow

While recording, **Transcribe** remains enabled and functions as **Stop and Transcribe**. The separate Stop button only ends the recording.

## Microphone permissions

Opening the page directly as `file://` can trigger microphone permission prompts on each recording because browsers do not always persist permissions for local-file origins. Hosting at a stable HTTPS origin (such as GitHub Pages) or using `http://localhost` is more reliable. On the hosted site, allow microphone access for that site in browser settings.
