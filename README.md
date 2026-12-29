# Documentaries from public police footage: automated video production

Python project that turns released footage, text and geodata into finished documentaries in 4K: graphics, animated maps, subtitles, audio mixing and editing.

Personal project by Mehmet Emir Zeyrek for his own Turkish YouTube channel. This repository presents the project; the source code is not public.

![Night scene with police lights, rendered in Blender](images/3d-scene.jpg)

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

| Automatically generated map with route | Route tracker on real aerial images |
|---|---|
| ![Automatically generated map with route](images/map.jpg) | ![Route tracker on real aerial images](images/route.jpg) |

| Traffic stop reconstructed in Blender | Emergency call graphic with sound wave |
|---|---|
| ![Traffic stop reconstructed in Blender](images/3d-scene-forest.jpg) | ![Emergency call graphic with sound wave](images/emergency-call.jpg) |

| Snowy New York street at night, built in Blender | Building facade in falling snow, built in Blender |
|---|---|
| ![Snowy New York street at night, built in Blender](images/3d-street-winter.jpg) | ![Building facade in falling snow, built in Blender](images/3d-facade.jpg) |

| Bank buildings at night, built in Blender | Safes with metal reflections, built in Blender |
|---|---|
| ![Bank buildings at night, built in Blender](images/3d-bank-buildings.jpg) | ![Safes with metal reflections, built in Blender](images/3d-safes.jpg) |

## How the content is handled

The videos are based on footage and documents released by public authorities, supplemented by press reports. Injuries and private details are blurred. Allegations are treated as allegations until there is a verdict.

## Technologies

Python (Pillow, NumPy), FFmpeg, Blender, Whisper for speech recognition, ElevenLabs for the narrator's voice, aerial images from USDA/USGS and road data from OpenStreetMap.

## Development

Developed with AI assistance.
