# Vertical Video & Cover Editor

Prepare one vertical video for TikTok, Instagram Reels, and YouTube Shorts. Keep captions, hooks, and faces clear of playback controls, then check that the cover still works when it’s cropped to a profile tile.

`fit-vertical-video` is a ChatGPT skill with optional Python and FFmpeg tools. Use it to finish a clip, audit an existing export, or create transparent guides for your editing timeline.

## Install in ChatGPT

1. Download the **skill ZIP** from this repository’s Releases.
2. In ChatGPT, open **Plugins → Skills → Add → Upload from your computer**, then select the ZIP.
3. Open a chat, attach your video, and ask ChatGPT to use **Vertical Video & Cover Editor**. Include your cover image, timed captions, or a clean copy of the footage if you have them.

The upload option requires access to Skills. See the [OpenAI Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## Try it

> Use Vertical Video & Cover Editor to prepare this clip for TikTok, Instagram Reels, and YouTube Shorts. Make one 1080 × 1920 cross-post, preserve the sound, and keep my captions and the speaker’s face clear. I’ll add a Related Video link on Shorts. Give me a clean cover, profile crop previews, and the exact time to select the cover in the video.

For feedback on a finished edit, ask for an **audit with timestamps**. For Premiere Pro, DaVinci Resolve, Final Cut, or CapCut, ask for a **transparent playback or cover guide**. Place the PNG edge to edge on the top track of a 9:16 timeline and hide it before exporting.

## What you get

| Output | What it’s for |
| --- | --- |
| Clean **1080 × 1920 MP4** | One cross-post by default, with separate versions available on request |
| Full-height **9:16 cover PNG** | A standalone cover for Instagram and a reference when selecting a video frame |
| **Playback previews** | See where captions, faces, and graphics may collide with platform controls |
| **Cover crop previews** | Check 9:16, centered 3:4, and centered 4:5 views when targeting all three platforms |
| **Cover timestamp and frame number** | Find the recommended frame in the TikTok and YouTube Shorts cover selectors |

The default organic playback guide reserves 60 px left, 210 px top, 150 px right, and 400 px bottom. The cover guide also accounts for the selected crops. These are planning estimates. App controls and profile tiles can vary by device and placement. Supply screenshots of your intended placement for a closer match. For paid or boosted posts, check the official template for the specific placement and CTA. See [placement guidance](references/placements.md).

If captions are already burned into the footage, provide a clean copy and an SRT or VTT to reposition the words independently. With only a flattened export, the edit may need to reframe the shot or fit it on a matte.

## Run the helpers locally

Use Python 3 with Pillow. Video rendering and frame extraction also require FFmpeg 7 or later and `ffprobe` on your PATH. Run these examples from the directory containing `SKILL.md`.

```bash
python -m pip install Pillow

# Generate transparent guides for an organic cross-post.
python scripts/layout.py guide --out playback-guide.png
python scripts/layout.py guide --kind cover --out cover-guide.png

# Fit an SDR source to the vertical canvas while preserving the whole picture.
python scripts/video.py input.mp4 vertical.mp4 --fit contain

# Extract a candidate cover, then generate the cover and placement previews.
ffmpeg -v error -ss 00:00:03 -i vertical.mp4 -frames:v 1 candidate.png
python scripts/layout.py cover --image candidate.png --title "Beat the Shutter" --out cover.png
python scripts/layout.py preview --image cover.png --out previews
```

Use `--related` when targeting Shorts with a Related Video link. Use `--platforms tiktok reels` to target a subset. If a custom cover must be selectable from the video, the renderer can replace a range of existing frames with an opaque 1080 × 1920 cover PNG. For example, replace frame 45 of a clip with at least 46 frames:

```bash
python scripts/video.py vertical.mp4 publish.mp4 --cover cover.png --frame 45 --frames 1
```

Frame numbers start at zero. The command prints the output timestamp for the frame to select. A frame already in the footage is often easiest to scrub to. The local video helper handles standard SDR renders. Shot tracking, editable subtitle placement, and HDR workflows may need a custom render.

## Repository contents

- [`SKILL.md`](SKILL.md) — Instructions for the ChatGPT workflow
- [`scripts/layout.py`](scripts/layout.py) — Safe areas, transparent guides, cover titles, and crop previews
- [`scripts/video.py`](scripts/video.py) — Vertical video framing and optional cover-frame replacement
- [`references/placements.md`](references/placements.md) — Platform margins, cover crops, and publishing references
