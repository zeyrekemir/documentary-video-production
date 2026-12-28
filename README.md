# Dokumentationen aus öffentlichen Polizeiaufnahmen: automatisierte Videoproduktion

Python-Projekt, das aus freigegebenen Aufnahmen, Texten und Geodaten fertige Dokumentationen in 4K erzeugt: Grafiken, animierte Karten, Untertitel, Tonmischung und Schnitt.

Eigenes Projekt von Mehmet Emir Zeyrek für einen eigenen türkischsprachigen YouTube-Kanal. Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich.

![Nachgestellte Verkehrskontrolle in 3D](bilder/3d-szene.jpg)

## Der Kanal in Zahlen

| | Stand 27.12.2026 |
|---|---|
| Aufrufe | 58.542 |
| Wiedergabezeit | rund 3.400 Stunden |
| Meistgesehenes Video | über 20.000 Aufrufe |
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

| Karte | Notruf-Ansicht | Hinweis vor dem Video |
|---|---|---|
| ![Automatisch erzeugte Karte](bilder/karte.jpg) | ![Grafik zu einem Notruf](bilder/notruf.jpg) | ![Hinweis für Zuschauer](bilder/hinweis.jpg) |

| Routenverfolgung auf echten Luftbildern | Nachgestellte Verkehrskontrolle in Blender |
|---|---|
| ![Routenverfolgung auf echten Luftbildern](bilder/route.jpg) | ![Nachgestellte Verkehrskontrolle in Blender](bilder/3d-szene-wald.jpg) |

## Umgang mit den Inhalten

Grundlage sind Aufnahmen und Unterlagen, die Behörden veröffentlicht haben, ergänzt durch Presseberichte. Verletzungen und private Angaben werden unkenntlich gemacht. Vorwürfe gelten bis zu einem Urteil als Vorwürfe.

## Technik

Python (Pillow, NumPy), FFmpeg, Blender, Whisper zur Spracherkennung, ElevenLabs für die Sprecherstimme, Luftbilder von USDA/USGS und Straßendaten von OpenStreetMap.

## Entwicklung

Entwickelt mit Unterstützung von KI.
