# QA (Testing Plan)

This plan is tailored to the subsystems visible in the repository (rendering/BGFX, archive loading, input/UI, audio backends, save/config).

## Test matrix (minimum)
**OS**
- Windows 10/11

**Modes**
- Windowed 1280×720
- Fullscreen 1920×1080
- Ultrawide (21:9) if possible

**Backends**
- D3D11 (and/or whatever BGFX selects by default)
- Optional: Vulkan

## Smoke test (run on every build)
### Launch / Exit
- [ ] Launch from build output directory
- [ ] Main menu renders correctly
- [ ] Enter gameplay (load a room/scene)
- [ ] Quit to desktop cleanly

### Rendering sanity
- [ ] Background visible (no missing texture)
- [ ] Actors/objects visible and animated (`actorList`, `anim`, `object`, `sprite`)
- [ ] Post-processing does not black-screen (`postProcessing`, blur/brightpass/composite)
- [ ] Window resize works
- [ ] Fullscreen toggle works; alt-tab returns safely

### Input sanity
- [ ] Movement + interact works
- [ ] Menu navigation works
- [ ] Controls menu updates bindings (if enabled)

### Audio sanity
- [ ] Music plays (`music.*`)
- [ ] No crackle on transitions

### Save/Load sanity
- [ ] Create a save
- [ ] Load it
- [ ] Restart app, load again

## Focused functional passes
### Resource/Archive loading
Files: `fileAccess`, `pak`, `hqr`, `unpack`, `hdArchive`
- [ ] Missing archive shows clear error
- [ ] Corrupt archive fails gracefully (no crash)
- [ ] HD assets load and fallback works

### Rendering regression pass
Files: `renderer*`, `bgfxGlue*`, shaders `*.sc`
- [ ] Post-processing effects on/off do not break compositing
- [ ] No GPU device lost issues on resize/toggles

### Save/Config regression pass
Files: `save`, `configRemaster`, `version`
- [ ] Backward compatibility with “golden saves” (keep a small set attached to issues or stored by QA)
- [ ] Config migration works (new config options don’t break existing users)

## Bug report template
When filing a bug, include:
- Build/version (from menu or logs)
- OS + GPU + driver version
- Repro steps
- Expected vs actual behavior
- Logs and a save/config if relevant