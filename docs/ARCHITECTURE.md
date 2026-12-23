# AutoMix Architecture

## Product modes

- **Auto:** AutoMix chooses the next track and proposes/executes supported transitions.
- **Manual:** the user controls track selection and mixer controls.
- **Hybrid:** AutoMix handles sequencing while the user can override, skip, reorder or lock tracks at any time.

## High-level components

### Frontend

- React + Vite + TypeScript
- Material UI with a premium dark interface
- Main areas: Library, Now Playing, Mixer and Smart Queue
- Provider abstraction for local files and Apple Music
- IndexedDB for local metadata and analysis results

### Local audio engine

- Web Audio API owns local-file playback and mixing.
- Two decks expose load, play, pause, seek, gain, EQ and tempo controls.
- A transition engine coordinates crossfades and beat-aligned transitions.
- Audio files remain in the browser; no audio upload is required.

### Analysis

Essentia.js/WebAssembly is the planned analysis layer for BPM, key, onset and energy features. Analysis should run locally where practical, with results cached in IndexedDB.

### Backend

Spring Boot provides application APIs and server-side Apple developer-token signing. PostgreSQL stores user preferences and saved session metadata. The backend must not receive or proxy protected Apple Music audio.

Initial API candidates:

- `GET /api/auth/apple/token`
- `GET /api/preferences`
- `PUT /api/preferences`
- `POST /api/sessions`
- `GET /api/sessions`

## Initial track profile

A local track analysis record may contain:

- Track identity and file metadata
- Duration
- Estimated BPM and confidence
- Estimated musical key and confidence
- Energy profile
- Intro/outro and transition-cue estimates
- Vocal-density estimate
- Analysis version and timestamp

Values are estimates, not guarantees. The UI should make confidence and unavailable analysis clear.

## Queue scoring (initial hypothesis)

The first candidate scoring model can weight:

- BPM compatibility: 0.30
- Key compatibility: 0.25
- Energy progression: 0.25
- Genre/style similarity: 0.10
- Transition suitability: 0.10

Treat these weights as tunable starting points. Evaluate against listening tests before presenting the score as objective quality.

## Key technical boundary

Apple Music playback is controlled through MusicKit JS. Protected Apple Music audio must not be extracted or sent through the custom Web Audio graph. Local-file playback can use the full two-deck engine. Cross-source transitions should initially be sequential handoffs.
