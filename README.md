# Confluence

**Confluence** is a custom world-generation pack for Minecraft powered by [Terra](https://github.com/PolyhedralDev/Terra).

> **Status:** Work in Progress — The pack is functional, but some aspects are still being refined and corrected.

## Overview

Confluence is a custom Minecraft world-generation project focused on creating a distinctive and configurable world through Terra's generation system.

The project includes custom terrain generation, biome distribution, generation stages, and reusable configuration presets.

## Features

- Custom world generation powered by Terra.
- Custom biome configurations.
- Custom biome-distribution presets.
- Configurable generation stages.
- Modular Terra configuration structure.
- Designed for continued development and refinement.

## Requirements

- Minecraft Java Edition
- [Terra](https://github.com/PolyhedralDev/Terra)
- A Minecraft server compatible with the Terra version used by this pack.

> Always verify Minecraft and Terra version compatibility before using the pack.

## Installation

1. Install the required version of Terra on your Minecraft server.
2. Download or clone this repository.
3. Place the Confluence pack in the directory used by Terra for custom packs.
4. Start or restart the server.
5. Configure your world to use the Confluence pack according to your Terra installation.

The exact installation path may vary depending on the Minecraft and Terra versions being used.

## Project Structure

The project follows Terra's configuration structure. Some of the main components include:

```text
Confluence/
├── pack.yml
├── customization.yml
├── biome-distribution/
│   ├── presets/
│   └── stages/
├── biomes/
└── ...
```

### Main components

| Component | Description |
|---|---|
| `pack.yml` | Main pack metadata and configuration. |
| `customization.yml` | Customization options for the pack. |
| `biomes/` | Custom biome definitions. |
| `biome-distribution/` | Biome distribution configurations. |
| `presets/` | Reusable generation presets. |
| `stages/` | Generation stages and related configurations. |

The structure may change as development continues.

## Development Status

Confluence is currently **functional but unfinished**.

Development is focused on improving:

- Terrain generation.
- Biome distribution.
- Biome transitions.
- Generation stages.
- Configuration consistency.
- Performance and stability.
- Bug fixes and edge cases.
- Additional world-generation content.

## Contributing

Contributions, suggestions, and bug reports are welcome.

When reporting an issue, please include:

- Minecraft version.
- Terra version.
- Description of the issue.
- Relevant configuration files.
- Server logs when applicable.
- Steps to reproduce the issue.

## Credits

World generation is powered by [Terra](https://github.com/PolyhedralDev/Terra).

## License

This project is licensed under the [MIT License](LICENSE).