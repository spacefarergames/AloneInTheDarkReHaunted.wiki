# Save/Config/Versioning

## Config
- Core config: `config.h`
- Remaster-specific config: `configRemaster.*`

Document here:
- Config file location
- Supported options (graphics, audio, controls)
- Defaults and migration behavior

## Save system
- `save.*` implements save/load.

Document here:
- Save file location
- Versioning strategy (save version number + compatibility expectations)
- Failure handling (corrupt save should not crash)

## Version/build info
- `version.*` should define build/version identifiers.
Recommended:
- Display version in the main menu and in logs