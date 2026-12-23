# SWTFU GTO Converter

**An experimental FBX-to-GTO conversion tool for Star Wars: The Force Unleashed.**

SWTFU GTO Converter is a Python-based tool designed to convert 3D character mesh data from FBX files into the proprietary GTO format used by *Star Wars: The Force Unleashed*.

The converter uses an existing GTO model as a template, preserving its original structure while replacing selected mesh data with information from an FBX file.

## Features

- Converts FBX mesh data into the game's GTO format.
- Uses an original GTO file as a structural template.
- Transfers mesh geometry, vertex data, indices, and skinning information.
- Preserves the original model structure as much as possible.
- Includes a simple Windows batch launcher.
- Designed to work alongside the Noesis GTO plugin.

## Requirements

- Windows
- Python 3
- An FBX model compatible with the original GTO skeleton and structure.
- The original GTO model that will be used as the template.
- Noesis with the `swtfu_gto.dll` plugin (for inspecting the resulting GTO file).

## How to Use

1. Extract the downloaded ZIP archive.
2. Run `Iniciar_SWTFU_GTO_Converter.bat`.
3. Select the source FBX file.
4. Select the original GTO file to use as a template.
5. Follow the instructions provided by the converter.
6. Open the generated GTO file in Noesis or test it in-game.

**Important:** The converter currently processes one submesh per conversion. Multiple submeshes may require separate conversion operations.

## Compatibility and Limitations

This is an experimental tool, not a universal FBX-to-GTO converter.

The conversion process relies on the source FBX being structurally compatible with the original GTO model, particularly regarding its skeleton, bone hierarchy, and mesh organization.

Results may vary depending on the model. Compatibility with arbitrary FBX files has not been established.

## Testing

The tool was developed and tested using a *Dark Apprentice* character model.

The resulting GTO file was successfully opened in Noesis using the `swtfu_gto.dll` plugin and subsequently tested in *Star Wars: The Force Unleashed*.

These tests demonstrate that the conversion workflow works with the tested model, but do not guarantee compatibility with other models.

## AI Disclosure

**This project was generated with the assistance of artificial intelligence (ChatGPT by OpenAI and Claude by Anthropic).**

The code, conversion logic, and supporting files were AI-generated during an experimental reverse-engineering project. The project was tested and refined through practical testing, but it should not be considered a professionally developed or fully validated tool.

## Disclaimer

This project is an unofficial community tool.

It is not affiliated with, endorsed by, or supported by Lucasfilm, Disney, Aspyr, or the original developers of *Star Wars: The Force Unleashed*.

Use at your own risk. Always keep backups of your original game files and models.

## Project Status

**Version:** 0.1  
**Status:** Experimental / Proof of Concept

Contributions, testing, bug reports, and feedback are welcome.
