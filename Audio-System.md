# Audio System

## Modules
- `music.*`
- `osystemAL.*` / `osystemAL_*` (OpenAL paths)
- `osystemSDL.cpp` (SDL path)

## QA checklist
- Music starts/stops correctly on state changes
- No audio stutter on room transitions
- Changing output device does not crash (if supported)
- Volume controls affect the correct channels