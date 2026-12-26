# SWTFU2 GTO Converter

**Experimental FBX-to-GTO conversion utility for Star Wars: The Force Unleashed II.**

This Python tool converts 3D character meshes from FBX into the proprietary GTO format used by *Star Wars: The Force Unleashed II*. It takes an existing GTO asset as a base template, keeping its core layout intact while swapping in geometry, vertex data, indices, and skinning weights from your custom FBX.

## Key Capabilities
- Exports FBX mesh data into game-ready GTO files for *SWTFU2*.
- Preserves original hierarchy using a template GTO model.
- Copies geometry, UVs, indices, and bone weights.
- Includes a Windows batch launcher (`Start_SWTFU2_GTO_Converter.bat`).
- Pairs with the Noesis GTO plugin for quick inspection.

## Requirements
- Windows OS with Python 3 installed.
- Source FBX rigged to a matching *SWTFU2* GTO skeleton.
- Original *SWTFU2* GTO file to act as the structural base.
- Noesis paired with `swtfu_gto.dll` to preview results.

## Usage
1. Unpack the downloaded archive.
2. Double-click `Start_SWTFU2_GTO_Converter.bat`.
3. Browse for your input FBX model.
4. Choose the base GTO template file.
5. Complete the prompts shown in the terminal.
6. Verify the output GTO in Noesis or load it in-game.

> **Note:** Only one submesh is handled per run. Models with multiple parts need separate passes.

## Limitations
Because this is an early prototype, arbitrary FBX files are not guaranteed to work. Your input model must match the target *SWTFU2* GTO's bone hierarchy and mesh setup.

## Verification & Testing
Built and validated using a *Dark Apprentice* character asset, which loaded cleanly in Noesis (`swtfu_gto.dll`) and rendered properly inside *Star Wars: The Force Unleashed II*. Other character rigs remain untested.

## AI Disclosure
This tool, its conversion logic, and documentation were created with assistance from OpenAI ChatGPT and Anthropic Claude during an experimental reverse-engineering effort. While verified through hands-on tests, treat it as an unofficial prototype.

## Disclaimer
Community-made project with no affiliation to Lucasfilm, Disney, Aspyr, or the original studio. Always back up original game archives before modifying files.

## Status
- **Release:** v0.1 (Alpha / Proof of Concept)
- Bug reports, test results, and pull requests are welcome.
