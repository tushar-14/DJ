# AutoMix

A browser-based smart automixer for local music files and Apple Music, with automatic sequencing and hands-on DJ controls.

## Product direction

AutoMix combines intelligent track selection with a practical two-deck mixing experience.

- **Local audio:** true browser-based two-deck mixing using the Web Audio API.
- **Apple Music:** browse authorized catalog/library content and control playback through MusicKit JS.
- **Hybrid control:** let AutoMix make suggestions and manage the queue while keeping manual override available.

> **Apple Music limitation:** Apple Music's protected playback is handled by its native MusicKit player. AutoMix will not capture, decode, proxy, or route protected Apple Music audio through its custom Web Audio mixer. Beatmatched overlapping transitions are therefore a local-audio feature; cross-source handoffs begin as sequential transitions.

## Planned stack

| Area | Technology |
| --- | --- |
| Frontend | React, Vite, TypeScript, Material UI |
| Local audio | Web Audio API |
| Audio analysis | Essentia.js / WebAssembly |
| Apple Music | MusicKit JS |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| Local metadata | IndexedDB |

## Repository layout

```text
frontend/       React application
backend/        Spring Boot API
docs/           Architecture and integration notes
```

## Getting started

The application scaffold is being added in the first implementation milestone. See [Architecture](docs/ARCHITECTURE.md) and [Apple Music integration](docs/APPLE_MUSIC.md) for the agreed technical boundaries.

## Development milestones

1. Frontend shell, theme, dashboard, local file import, Apple Music authorization, library and basic queue.
2. Local two-deck audio engine and transport controls.
3. Track analysis: BPM, musical key, energy and transition suitability.
4. Hybrid automix: automatic/manual modes, overrides, skip, reorder and track lock.
5. Testing, polish and deployment.

## Security principles

- Keep the Apple Music private key and developer-token signing on the backend.
- Never upload local audio files by default.
- Store local track metadata and analysis in browser storage.
- Do not expose secrets in frontend environment variables or commit them to Git.
