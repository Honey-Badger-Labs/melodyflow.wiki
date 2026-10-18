# Repo structure

| File | What it is |
|---|---|
| `index.html` | The app: engine, arrangements, songbook, register, capture, editor |
| `instruments.js` | Instrument model (drum, ukulele): tokens, pitches, voicing, shared notation |
| `fretboard.js`, `fretboard-view.js` | Chord fingering search and chord boxes (shows which finger stays put) |
| `tab.js` | Ukulele tablature |
| `playalong.js` | Timing of chords, strums and melody notes for the play-along |
| `listen.js` | Mic analysis: YIN for notes, 12-note chroma for chords, onset detection |
| `songbook.js` | Your songs, saved as text in the book's notation |
| `practice.js` | Chord-change drill scheduler |
| `sw.js`, `manifest.webmanifest` | Offline cache and install |
| `make-icons.js`, `icon*` | Icons generated from the pad-wheel geometry |
| `test/` | Unit tests + smoke test |
| `docs/screenshots/` | Screenshots |

Full detail: [README](https://github.com/Honey-Badger-Labs/melodyflow#readme).
