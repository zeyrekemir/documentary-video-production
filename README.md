# Documentaries from public police footage: automated video production

Python project that turns released footage, text and geodata into finished documentaries in 4K: graphics, animated maps, subtitles, audio mixing and editing.

Personal project by Mehmet Emir Zeyrek for his own Turkish YouTube channel. This repository presents the project; the source code is not public.

![3D reconstruction of a traffic stop](bilder/3d-szene.jpg)

## The channel in numbers

| | As of 27 December 2026 |
|---|---|
| Views | 58,542 |
| Watch time | around 3,400 hours |
| Most watched video | over 20,000 views |
| Published videos | 20 |
| Subscribers | 236 |
| Online since | November 2026 |

Source: YouTube statistics of the channel.

## How it works

```mermaid
flowchart LR
  Q[Released footage] --> W[Speech recognition with timestamps]
  W --> U[Translated subtitles]
  P[Edit plan in Python] --> R[Rendering per segment]
  U --> R
  G[Aerial images and road data] --> R
  R --> M[Audio mix]
  M --> F[4K video]
  F --> K[Checks]
```

- **Rendering:** every segment has a checksum. After a change only the affected segments are rendered again, several at the same time.
- **Maps:** camera moves over aerial images; route and places appear in time with the narration.
- **Sound:** music and effects are generated with NumPy; the music gets quieter automatically when someone speaks.
- **3D scenes:** reconstructed moments made in Blender, always labelled as a reconstruction on screen.
- **Checks:** loudness, silence and running time are measured, cuts and subtitles are reviewed.

| Map | Emergency call view | Notice before the video |
|---|---|---|
| ![Automatically generated map](bilder/karte.jpg) | ![Graphic for an emergency call](bilder/notruf.jpg) | ![Viewer notice](bilder/hinweis.jpg) |

| Route tracker on real aerial images | Traffic stop reconstructed in Blender |
|---|---|
| ![Route tracker on real aerial images](bilder/route.jpg) | ![Traffic stop reconstructed in Blender](bilder/3d-szene-wald.jpg) |

## How the content is handled

The videos are based on footage and documents released by public authorities, supplemented by press reports. Injuries and private details are blurred. Allegations are treated as allegations until there is a verdict.

## Technologies

Python (Pillow, NumPy), FFmpeg, Blender, Whisper for speech recognition, ElevenLabs for the narrator's voice, aerial images from USDA/USGS and road data from OpenStreetMap.

## Development

Developed with AI assistance.
