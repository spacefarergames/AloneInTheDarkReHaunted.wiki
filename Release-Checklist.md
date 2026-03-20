# Release Checklist

## Build
- [ ] Clean configure + build (Release)
- [ ] Version number updated (`version.*`)
- [ ] Shaders regenerated/embedded if any `.sc` changed

## QA
- [ ] Smoke test passed
- [ ] Rendering regression pass passed (resize/fullscreen/alt-tab)
- [ ] Save/load sanity + golden saves
- [ ] Audio sanity

## Packaging
- [ ] Required archives/paks included
- [ ] Config defaults verified
- [ ] README updated (if needed)