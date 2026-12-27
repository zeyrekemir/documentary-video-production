# KOD 911: Dokumentationen aus öffentlichen Polizeiaufnahmen

Python-Projekt, das aus freigegebenen Aufnahmen, Texten und Geodaten fertige Dokumentationen in 4K erzeugt: Grafiken, animierte Karten, Untertitel, Tonmischung und Schnitt.

Eigenes Projekt von Mehmet Emir Zeyrek für den türkischsprachigen YouTube-Kanal [KOD 911](https://www.youtube.com/@kod911sos). Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich.

![Kanalbanner von KOD 911](bilder/banner.jpg)

## Der Kanal in Zahlen

| | Stand 27.12.2026 |
|---|---|
| Aufrufe | 58.542 |
| Wiedergabezeit | rund 3.400 Stunden |
| Meistgesehenes Video | [über 20.000 Aufrufe](https://youtu.be/NV51VgjvMuw) |
| Veröffentlichte Videos | 20 |
| Abonnenten | 236 |
| Online seit | November 2026 |

Quelle: YouTube-Statistik des Kanals.

## Ablauf

```mermaid
flowchart LR
  Q[Freigegebene Aufnahmen] --> W[Spracherkennung mit Zeitstempeln]
  W --> U[Übersetzte Untertitel]
  P[Schnittplan in Python] --> R[Rendern je Abschnitt]
  U --> R
  G[Luftbilder und Straßendaten] --> R
  R --> M[Tonmischung]
  M --> F[4K-Video]
  F --> K[Prüfung]
```

- **Rendern:** Jeder Abschnitt hat eine Prüfsumme. Nach einer Änderung werden nur die betroffenen Abschnitte neu berechnet, mehrere davon gleichzeitig.
- **Karten:** Kamerafahrt über Luftbilder, Route und Orte erscheinen passend zum gesprochenen Text.
- **Ton:** Musik und Effekte werden mit NumPy selbst erzeugt; die Musik wird unter Gesprächen automatisch leiser.
- **3D-Szenen:** Nachgestellte Momente aus Blender, im Bild immer als Rekonstruktion gekennzeichnet.
- **Prüfung:** Messung von Lautstärke, Stille und Laufzeit, Kontrolle der Schnitte und Untertitel.

| Karte mit Route | 3D-Rekonstruktion |
|---|---|
| ![Karte mit Fluchtroute](bilder/karte.jpg) | ![Nachgestellte Verkehrskontrolle in 3D](bilder/3d-szene.jpg) |

| Notruf-Ansicht | Hinweis vor dem Video |
|---|---|
| ![Grafik zu einem Notruf](bilder/notruf.jpg) | ![Hinweis für Zuschauer](bilder/hinweis.jpg) |

## Umgang mit den Inhalten

Grundlage sind Aufnahmen und Unterlagen, die Behörden veröffentlicht haben, ergänzt durch Presseberichte. Verletzungen und private Angaben werden unkenntlich gemacht. Vorwürfe gelten bis zu einem Urteil als Vorwürfe.

## Weitere Kanäle

- [CODE 911 Documentary](https://github.com/zeyrekemir/code-911-documentary): englische Ausgabe, im Aufbau
- [Classified Constant](https://github.com/zeyrekemir/classified-constant): englischsprachige Dokumentationen aus Gerichtsakten und freigegebenen Dokumenten

## Technik

Python (Pillow, NumPy), FFmpeg, Blender, Whisper zur Spracherkennung, ElevenLabs für die Sprecherstimme, Luftbilder von USDA/USGS und Straßendaten von OpenStreetMap.

## Entwicklung

Entwickelt mit Unterstützung von KI.
