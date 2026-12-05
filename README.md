# ClipCutter

Browser-based video splitter. Select a local video, choose a clip duration in seconds, and export individual MP4 clips or a ZIP archive.

## Run locally
Requires Node.js 18+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Features
- Select or drag-and-drop a local video
- Adjustable clip duration in seconds (15, 30, 60, 120 second presets)
- Automatic final partial clip
- MP4 export and individual downloads
- Download all clips as a ZIP
- FFmpeg.wasm processes video in your browser; video files are not uploaded

The first processing run downloads the FFmpeg WebAssembly engine. Large videos need sufficient browser memory and processing time.
