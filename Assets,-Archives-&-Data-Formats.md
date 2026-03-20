# Assets, Archives & Data Formats

This project loads game data from archives/packs. The following modules are relevant:
- `fileAccess.*`: file I/O abstraction
- `pak.*`: pack format handling
- `hqr.*`: HQR archive handling
- `unpack.*`: decompression/unpacking utilities
- HD pipeline:
  - `hdArchive.*`
  - `hdBackground.*`
  - `hdBackgroundRenderer.*`

## Where do assets live?
Update this section once confirmed (common options):
- Same directory as the executable
- A `data/` folder adjacent to the executable
- User profile/appdata folder

## Failure behavior expectations
When data is missing/corrupt:
- The game should fail gracefully with an error message (no crash)
- Logs should show which file was missing and the search paths used

## Adding/replacing assets
Document:
- Which archive contains which asset class (backgrounds, models, audio)
- Any naming conventions
- Any pre-processing steps