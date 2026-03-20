# Architecture Overview

## High-level flow
Typical flow (confirm names as needed):
1. **Startup** (`main.cpp`)
2. **Initialize systems**
   - Platform/window/input (SDL)
   - Renderer (BGFX)
   - Audio (OpenAL/SDL audio)
   - Resource system (archives/paks)
   - UI menus
3. **Main loop** (`mainLoop.*`)
   - Poll input
   - Advance simulation (`gameTime.*`, `life.*`, `sequence.*`)
   - Update room state (`room.*`)
   - Render frame (`renderer*`, `postProcessing.*`)
4. **Shutdown**
   - Save config/state if required
   - Release resources

## Subsystems
### Rendering
- BGFX-backed renderer (`rendererBGFX.cpp`, `bgfxGlue.*`)
- Custom shaders and post-processing stages

### Resource loading
- Archive/pack formats handled by `hqr.*`, `pak.*`, `unpack.*`
- File I/O abstraction `fileAccess.*`
- Optional HD pipelines (`hdArchive.*`, `hdBackground*`)

### Gameplay
- Rooms, objects, actors, and sequences are split into modular files (`room.*`, `object.*`, `actorList.*`, `sequence.*`, `life.*`)

### UI/Input
- Menus for startup/system/controls
- Central input processing in `input.*`

### Audio
- Multiple backend implementations via `osystem*`
- Music handling in `music.*`