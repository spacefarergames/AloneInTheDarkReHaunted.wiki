# Troubleshooting

## Black screen on launch
- Verify required data files are present
- Try forcing a different renderer backend (if supported)
- Disable post-processing (if configurable)

## Missing textures / assets
- Confirm working directory
- Confirm archives/paks exist and are readable
- Check logs for asset search paths

## No audio
- Verify output device works
- Switch audio backend (if configurable)
- Check for OpenAL/SDL initialization errors in logs

## Crashes
- Collect crash dump/logs (see **Debugging & Diagnostics**)
- Include `version` info