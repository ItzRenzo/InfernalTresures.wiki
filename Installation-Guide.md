# Installation Guide

## Requirements

- **Minecraft Server**: 1.20 or higher
- **Server Software**: Spigot, Paper, or compatible
- **Java Version**: 17 or higher

## Step-by-Step Installation

### 1. Download the Plugin

- Download the latest `InfernalTreasures-1.0.jar` from the [releases page](../../releases)
- Make sure you download the correct version for your server

### 2. Install the Plugin

1. Stop your server
2. Place the JAR file in your server's `plugins` folder
3. Start your server
4. The plugin will generate default configuration files

### 3. First Setup

After installation, you'll find these new files in `plugins/InfernalTreasures/`:

- `config.yml` - Main configuration
- `messages.yml` - Customizable messages
- `blocks.yml` - Block-specific spawn chances
- `biomes/` folder - Biome loot tables

### 4. Basic Configuration

Edit `config.yml` to adjust basic settings:

```yaml
treasure:
  spawn-chance: 15  # Adjust this value (0-100)