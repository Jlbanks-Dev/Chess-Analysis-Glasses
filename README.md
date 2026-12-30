# Chess Analysis Glasses

A Meta Ray-Ban Display chess training app concept.

The first milestone is a camera behavior test: determine whether a third-party Web App live camera stream, and reading one frame locally for analysis, lights the glasses' outside capture LED.

## Current test

`index.html` is a standalone 600 × 600 Web App test page with three steps:

1. Start live view
2. Read one frame locally
3. Stop camera

Nothing is recorded, saved, or uploaded by the test page.

Camera access requires Meta Ray-Ban Display software v131 or later, a verified Wearables Developer account, and Developer Mode enabled. Web Apps added by URL or shortcut do not receive camera access.

## Product direction

- Minimal move display, for example `Nf3` and `g1 → f3`
- Fair-play-safe training, puzzle, bot, study, and post-game analysis modes
- No engine assistance during live games against people
- No camera use if the capture LED cannot stay off; imported positions, voice entry, or an electronic board are fallback inputs
