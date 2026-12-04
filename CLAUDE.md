# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Python pipeline that renders animated children's-song (Kinderlied) videos from a YAML description of the song, scenes, and characters. Output is a 1080p/30fps MP4 plus a YouTube description text file. All source comments and the CLI are in German; keep new code/comments consistent with that unless told otherwise.

## Commands

```
.venv/bin/python -m kinderlied info    songs/lied.yaml                  # print timeline: sections, scenes, choreography
.venv/bin/python -m kinderlied bilder  songs/lied.yaml 5 30.5            # render still PNGs at given timestamps
.venv/bin/python -m kinderlied render  songs/lied.yaml --vorschau       # fast preview: 960x540 @ 24fps
.venv/bin/python -m kinderlied render  songs/lied.yaml                  # full render: 1920x1080 @ 30fps
.venv/bin/python -m kinderlied render  songs/lied.yaml --nur 03_refrain,outro   # re-render only these segments
```

No test suite, linter, or build step exists in this repo. `ffmpeg` must be on PATH; `requirements.txt` covers `numpy`, `pillow`, `pyyaml`. Optional, for automatic lyric timing from a vocal recording: `mlx-whisper` (Apple Silicon) or `faster-whisper`.

Output files land next to the input YAML: `lied.mp4`, `lied_beschreibung.txt`, `lied_musik.wav` (only when no `audio:` is given), and `lied_segmente/` (per-segment MP4s, reused across `--nur` re-renders).

## Architecture

**Pipeline stages**, each in its own module, run in this order from `__main__.py`:

1. `config.py` — parses the song YAML into a `Song` dataclass tree (`Song` → `Section` → `Line` → `Syllable`, plus `Character`). Validates scene/choreo/effect/accessory names against fixed vocabularies. Syllables are marked with `-` in lyric text (`"Fünf klei-ne Nacht-lich-ter"`); a literal hyphen is escaped as `--`.
2. `timing.py` — fills in `start`/`dur` on every `Syllable` and `start`/`end` on every `Section`, by one of four methods selected via `timing:` in the YAML: `generiert` (rhythm derived from BPM/bars, for placeholder music), `labels:<file>` (Audacity label-track export, one mark per lyric line, syllables spread rhythmically within it), `whisper` (word-level timestamps from a vocal recording via `mlx-whisper`/`faster-whisper`, fuzzy-matched to lyrics with `difflib`), or `auto` (tries whisper if `audio:` is set, else falls back to `generiert`). This step must run before rendering — section/syllable timing is required input to `Director`.
3. `director.py` — the core compositor. **Every frame is a pure function of time `t`** (`Director.frame(t) -> PIL.Image`): character positions/choreography (`char_state`, `_mode_pos`), scene selection and crossfades, the counting mechanic (characters flying in/out when `anzahl` changes between sections), refrain camera zoom, karaoke lyric rendering (syllable-by-syllable coloring, paginated two lines at a time), mouth/blink animation keyed off syllable onsets, and the title/outro overlay. This statelessness is what makes segment-parallel and `--nur` partial rendering possible — no stage depends on frames rendered before or after it.
4. `scenes.py` / `characters.py` / `effects.py` — drawing primitives used by `Director`: scene presets (`PRESETS`: sky/foliage/house per `nacht|tag|herbst|winter`), character sprites + accessories, and particle effects (also `position = f(t)`, stateless for the same reason).
5. `music.py` — generates placeholder melody + synthesizes audio (glockenspiel/bass/pad/beat) when no `audio:` recording is supplied. Melody is deterministic from section type + line position (so verses share a recognizable tune) and the `seed` config value.
6. `render.py` — orchestrates everything: splits the song into segments (intro, each section, outro), encodes each via a raw-RGB pipe into `ffmpeg` using a `ProcessPoolExecutor` (one process per segment, reused across `--nur` re-renders since existing segment files are skipped), concatenates losslessly, then muxes in audio (generated WAV or the user's recording, trimmed to `song.total`).

**Key invariant to preserve when editing `director.py`/`effects.py`/`scenes.py`:** any new visual state must be computable from `t` and the already-finalized `Song`/`Section`/`Syllable` timing alone — no cross-frame mutable state — or segment-parallel rendering and `--nur` will silently produce wrong/inconsistent output at segment boundaries.

Song YAML files live in `songs/`; see `README.md` for the full YAML schema (top-level fields, `figuren`, `abschnitte`, allowed scenes/choreos/effects/accessories) and for how the counting mechanic, scene transitions, and camera/lyric behavior are meant to look.
