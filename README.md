# RivoCaption browser runtime branch

This orphan branch contains only browser-served runtime assets:
- FFmpeg ESM module + FFmpeg WASM (audio extraction/conversion).
- ONNX Runtime Web WASM for local model inference.

The active website is published separately. GitHub Pages **cannot serve this branch directly**; the Pages assembly workflow checks out this branch and copies these files into the final published site.

Assets are third-party runtimes; original package licenses apply. These binary files are not model weights.
