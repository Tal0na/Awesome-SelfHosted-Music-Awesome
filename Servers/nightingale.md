# 🎧 Nightingale

Self-hosted karaoke server that turns the songs in your music library into karaoke.

---

## ⭐ Features

- **Support:** ✅ Local folder, Plex, Jellyfin, Navidrome
- **License:** GPL-3.0-or-later
- **Open Source:** ✅ Yes
- **Price:** 🆓 Free
- **Rating:** ⭐⭐⭐⭐⭐
- **Last Update:** 🟢 Actively maintained
- **Highlights:**
  - Generates the **karaoke layer itself**: neural network stem separation and transcribed, timed lyrics
  - **Pitch scoring** for one to four local players, with scoreboards and profiles
  - **Queue** that guests join from a phone browser
  - **Desktop app** (Linux, macOS, Windows) sharing the same core as the server
  - **Docker** images for CPU and CUDA, plus Linux x86_64/aarch64 server binaries
  - GPU acceleration is optional and analysis results are cached per song

Nightingale analyzes tracks locally with bundled models, so no cloud service is involved. The web mode is the same karaoke engine as the desktop release: library browsing, source management, playback with a pitch graph, and multiplayer scoring all run from the server, and phones only need the queue link.
