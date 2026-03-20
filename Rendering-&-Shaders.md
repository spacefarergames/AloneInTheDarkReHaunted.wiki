# Rendering & Shaders

## Key files
- BGFX integration: `bgfxGlue.*`, `rendererBGFX.cpp`
- Renderer interface/core: `renderer.*`
- Post-processing: `postProcessing.*`
- Shaders:
  - Background: `background_*`
  - Masking: `maskBackground_*`, `maskHDBackground_ps.sc`
  - Fullscreen: `vs_fullscreen.sc`, `vs_fullscreen.sc`
  - Post-process stages: `blur_ps.sc`, `brightpass_ps.sc`, `composite_ps.sc`, `noise_ps.sc`, `selective_noise_ps.sc`
  - SSAO: `ssao_ps.sc`, `ssao_blur_ps.sc`
  - Varyings: `*.varying.def.sc`

## Debugging rendering issues
Checklist:
- Verify correct backend selected (D3D11/D3D12/Vulkan depending on platform)
- Validate shader compilation/embedding step is up-to-date
- Test window resize and fullscreen toggles
- If you see black screen:
  - check render targets creation
  - validate post-processing chain and uniform bindings

## Shader workflow
If shaders are embedded:
- Modify `.sc` files
- Run shader embedding script (see `generate_embedded.ps1`)
- Rebuild