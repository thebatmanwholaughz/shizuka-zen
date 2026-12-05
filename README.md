# Shizuka — Zen Music & Focus Studio

A self-contained, zero-build static web app featuring reactive canvas scenes, procedural Web Audio nature sounds, a focus timer, and support for importing your own MP3/WAV/OGG/M4A music.

## Deploy to Vercel via GitHub

1. **Push to GitHub**: Upload the contents of this `shizuka-zen/` folder (`index.html` and `README.md`) to a new GitHub repository.
2. **Import in Vercel**: Go to [vercel.com/new](https://vercel.com/new) and import your GitHub repository.
3. **Deploy**: Keep **Framework Preset** as `Other` (no build step or install command needed) and click **Deploy**. Your app will be live immediately at `/`.

## Adding Your Own Music

- Click **Music Library** in the top-right header (or press `L`, or click the track name in the bottom dock), then click **Import Your Own Music**.
- You can also **drag and drop** `.mp3`, `.wav`, `.ogg`, `.m4a`, or `.flac` files directly onto the page.
- Imported tracks are saved locally in your browser (`IndexedDB`, up to 50 MB per file and 250 MB / 50 tracks total, with browser quota handling and a storage usage meter in the Music Library) so they stay available across refreshes, and mix seamlessly with **Flowing Brook**, **Soft Rain**, **Mountain Wind**, and **Warm Noise**.

## Keyboard Shortcuts

- `Space` — Play / Pause audio
- `L` — Open / Close **Music Library**
- `M` — Open / Close **Nature & Sound Mixer**
- `B` — Toggle **Flowing Brook** nature sound
- `[` / `]` — Previous / Next track
- `1`–`4` — Switch visual scenes (*Still Pond*, *Ink Valley*, *Floating Garden*, *Zen Sand*)
- `T` — Start / Pause focus timer
- `Z` — Toggle distraction-free **Zen Mode**
