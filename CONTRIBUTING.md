# Contributing to vibe-shader

欢迎改进 Meridian 的渲染、性能、兼容性和文档。保留 Minecraft Java / Iris 的 shaderpack 接口，区分审美变化与可验证技术修复。

## Local validation

Follow the tools and dependencies described in README and the Validate shaders workflow. From the repository root:

```sh
python tools/audit_pack.py
python tools/validate_glsl.py
python tools/validate_profiles.py
python -m unittest discover -s tools -p 'test_*.py' -v
```

Render previews with `python tools/render_preview.py --output dist/previews` for visual changes. A compiler/profile check does not prove in-game visual quality. Test on the intended Minecraft/Iris versions when available, including affected quality presets and weather/day-night transitions.

## Review evidence

State Minecraft/Iris/driver versions, hardware, resolution, shader profile and reproduction scene. Include before/after screenshots for visible changes, with comparable conditions; report measured performance and known limitations. Preserve shader interfaces, package layout and notices. Do not commit incidental dist output or run the release-publishing workflow for a contribution review.


## Contribution workflow

Search existing issues and PRs, then submit a focused branch from the default branch. Use the account's shared issue and pull-request templates. Describe the intended change, a practical reproduction, actual checks and what remains unverified. Security-sensitive details should go through a private vulnerability-reporting channel if enabled or directly to a maintainer privately. Keep credentials, personal content and unrelated changes out of the patch.

Contributions must be yours to submit, compatible with the existing [MIT license](LICENSE), and preserve applicable notices. Human and AI-assisted changes use the same evidence and review standard.
