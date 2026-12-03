# Gameplay Clip Cutter

A local **Streamlit** panel that receives a gameplay video, **finds the highlights automatically** (screen + audio) and cuts them in horizontal or vertical **9:16** with a top banner and a webcam area.

🇧🇷 *Painel local que recebe o vídeo da gameplay, detecta os melhores momentos por tela e áudio e gera os cortes em horizontal ou vertical 9:16.*

> Showcase repository: documentation only, the source code is kept private. Personal project.

## Features

- **Detection:** by screen region, by audio peaks and by cross-confirmation; the "audio + screen" mode checks the screen only near audio peaks, which is much faster on long videos.
- **Cut rules:** starts 7–10 s before the event, ends 7 s after the last one, and merges events closer than 15 s into one clip (double, triple, squad...). All values are configurable.
- **Ranking:** each clip gets a score from event count and audio energy; "keep only the best N".
- **Editor:** approve or discard clips, adjust start/end, apply effects (on-screen text, logo, fade, equal volume, color boost) and generate the final version.
- **Queue:** process several videos at once with saved per-game profiles.
- **Speed:** uses the GPU encoder when available and falls back to a fast CPU mode; a "maximum quality" mode is also available.
- **Installation check:** verifies the files against a manifest.

## Architecture

```
app.py            entry point and sidebar
modules/          config, detectors, cutting rules, effects, ranking, encoder, pipeline, profiles, verifier
paginas/          pages: cuts, editor, queue, profiles, settings
```

Detection, cutting and effects are separate modules, so each rule can be tuned or replaced without touching the UI.

## Tech stack

Python · Streamlit · OpenCV · NumPy · FFmpeg

## How it is used (Windows)

Install Python 3.10+, run the installer script (libraries and FFmpeg via winget) and start the panel, which opens in the browser.

## Privacy

Videos, saved profiles and generated clips stay on the computer and are not published.
