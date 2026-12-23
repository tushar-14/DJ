# Apple Music Integration

## Planned integration

Use MusicKit JS for user authorization, catalog/library browsing and native playback control.

Official references:

- https://developer.apple.com/musickit/
- https://developer.apple.com/documentation/musickitjs

## Token handling

- The backend signs and serves Apple Music developer tokens.
- Keep the Apple private key on the server.
- Never commit the private key or developer token to the repository.
- The frontend requests a developer token from the backend and uses MusicKit JS for authorization.

## Playback boundary

Apple Music protected playback remains inside the MusicKit-managed player. Do not capture, decode, proxy, download, or route protected Apple Music audio into the custom Web Audio mixer.

This means:

- Apple Music mode can support library/catalog browsing, queue planning and native playback controls.
- Local-file mode can support two-deck mixing and custom beatmatched transitions.
- Cross-source transitions should initially use a sequential handoff, not overlapping custom mixing.

## Configuration

Use server-side environment variables for Apple developer credentials. Provide only non-secret configuration to the frontend. Add an `.env.example` with placeholder names when backend implementation begins; never add real credentials.
