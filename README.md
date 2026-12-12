# AlbumJAM MP3 Web Player (`albumjamcore`)

A lightweight, zero-dependency, single-file web audio player (`index.html`) built to play MP3 files and local folders directly in your browser—online or offline, with no backend or build step required.

## Features

- **Local File & Folder Playback:** Load individual MP3s (**Select MP3s**) or entire directory trees (**Load Folder**), automatically grouped into folder tabs.
- **Zero Dependencies:** Everything lives inside a single self-contained `index.html` file using native HTML5 Audio and browser `Blob` URLs.
- **Full Transport & Queue Controls:** Play/Pause, Next/Previous, Random Play, Repeat modes (Continuous across folders, Repeat Current Song `R`, Single Play `1`), and instant track search/filtering.
- **Multi-Language & Theme Support:** Built-in UI localization across 15 languages, Dark/Light modes, 6 accent color palettes, responsive mobile layout, and a floating mini-player dock.
- **Privacy-First:** Audio files stay locally in your browser session and are never uploaded to any server.

## Quick Start

### Option 1: Run with Python (Recommended)
```bash
cd ~/projects/albumjamcore
python3 -m http.server 8000
