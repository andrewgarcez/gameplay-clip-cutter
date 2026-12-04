# Gameplay Clip Cutter

A local **Streamlit** panel that receives a gameplay video, **finds the highlights automatically** (screen + audio) and cuts them in horizontal or vertical **9:16** with a top banner and a webcam area.

🇧🇷 *Painel local que recebe o vídeo da gameplay, detecta os melhores momentos por tela e áudio e gera os cortes em horizontal ou vertical 9:16.*

> Personal project. Showcase repository: documentation only, the source code is kept private.

## Features

- **Detection:** by screen region, by audio peaks and by cross-confirmation; the "audio + screen" mode is much faster on long videos.
- **Cut rules:** starts a few seconds before the event, ends shortly after the last one, and merges events that happen close together into a single clip. All values are configurable.
- **Ranking:** each clip gets a score; "keep only the best N".
- **Editor:** approve or discard clips, adjust start/end, apply effects (on-screen text, logo, fade, equal volume, color boost) and generate the final version.
- **Queue:** process several videos at once with saved per-game profiles.
- **Speed:** uses the GPU encoder when available; a "maximum quality" mode is also available.

## Tech stack

Python · Streamlit · OpenCV · NumPy · FFmpeg

## Privacy

Videos, saved profiles and generated clips stay on the computer.
