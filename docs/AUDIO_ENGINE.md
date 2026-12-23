# Local Audio Engine

## Scope

The custom audio engine is for user-selected local audio files only.

## Planned modules

- `AudioEngine`: owns the AudioContext and shared audio graph.
- `Deck`: manages one loaded local track and its playback nodes.
- `Crossfader`: controls deck blend and fade curves.
- `TransitionEngine`: schedules fades and supported beat-aligned transitions.
- `BpmAnalyzer`, `KeyAnalyzer`, `EnergyAnalyzer`: analysis adapters.

## Browser flow

1. User selects local files or a folder.
2. The browser reads file metadata and creates object URLs as needed.
3. Track analysis runs locally and is cached in IndexedDB.
4. The user loads tracks into Deck A and Deck B.
5. The engine schedules playback and mixer changes through the Web Audio API.

## Implementation considerations

- Create or resume AudioContext only after a user gesture.
- Revoke object URLs when tracks are removed or no longer needed.
- Handle unsupported formats and decode failures visibly.
- Keep analysis work off the main UI path where possible.
- Avoid assuming BPM/key estimates are correct; expose confidence and allow manual correction.
- Test browser autoplay restrictions and audio-device behavior.

Reference: https://mtg.github.io/essentia.js/docs/api/
