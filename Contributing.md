# Contributing

## Development setup
- Follow [[Build & Run]]
- Prefer small, focused changes
- When changing rendering/shaders, run the rendering regression pass in [[QA (Testing Plan)]]

## Coding guidelines
- Keep platform-specific code isolated (see `osystem*`)
- Prefer clear error messages for missing/corrupt data (archives/paks)
- Keep save/config changes backward-compatible when possible

## Before you open a PR
- Run smoke test
- Run focused pass relevant to your changes (rendering/audio/save/etc.)
- Attach screenshots/logs for visual changes