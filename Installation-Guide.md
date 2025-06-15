# Installation Guide

This guide will walk you through installing InfernalTreasures on your Minecraft server.

## 📋 Prerequisites

Before installing InfernalTreasures, ensure your server meets these requirements:

- **Minecraft Server Version**: 1.20 or higher
- **Java Version**: 17 or higher
- **Server Software**: Spigot, Paper, or compatible fork
- **Server Access**: Ability to restart the server and edit configuration files

## 📥 Download

1. Visit the [[InfernalTreasures releases page](https://github.com/ItzRenzo/InfernalTresures/releases)](https://github.com/ItzRenzo/InfernalTresures/releases)
2. Download the latest `InfernalTreasures-x.x.jar` file
3. **Important**: Make sure to download the correct version for your server

## 🔧 Installation Steps

### Step 1: Server Shutdown
Stop your Minecraft server to prevent any conflicts during installation.

### Step 2: Plugin Installation
1. Navigate to your server's `plugins` directory
2. Place the downloaded `InfernalTreasures-x.x.jar` file in the `plugins` folder

### Step 3: Server Restart
Start your Minecraft server. The plugin will automatically:
- Generate configuration files
- Create biome-specific loot tables
- Set up default permissions

### Step 4: Verify Installation
1. Join your server as an administrator
2. Run the command `/treasure info` to verify the plugin is working
3. Check the server console for any error messages

## 📁 Generated Files

After first startup, InfernalTreasures will create the following structure:

```
plugins/
└── InfernalTreasures/
    ├── config.yml                 # Main configuration
    ├── blocks.yml                 # Block-specific settings
    ├── holograms.yml              # Hologram configuration
    └── biomes/                    # Biome-specific loot tables
        ├── desert.yml
        ├── forest.yml
        ├── ocean.yml
        ├── plains.yml
        ├── mountains.yml
        ├── swamp.yml
        ├── jungle.yml
        ├── taiga.yml
        ├── savanna.yml
        ├── badlands.yml
        ├── nether.yml
        └── end.yml
```

## ⚙️ Initial Configuration

### Basic Setup
1. Open `plugins/InfernalTreasures/config.yml`
2. Adjust the base spawn chance (default: 15%)
3. Configure effects and announcements as desired
4. Set player hourly limits if needed

### Example Basic Configuration:
```yaml
treasure:
  spawn-chance: 15
  effects:
    sound: true
    particles: true
    announce-finds: true
  hourly-limit: 50
```

## ✅ Testing Installation

### Quick Test
1. Join your server in Creative mode
2. Use `/treasure spawn common` to spawn a test treasure
3. Mine some stone blocks to test natural treasure generation
4. Verify holograms appear above treasures (if enabled)

### Console Verification
Check your server console for these messages on startup:
```
[INFO] [InfernalTreasures] Plugin enabled successfully!
[INFO] [InfernalTreasures] Loaded X biome configurations
[INFO] [InfernalTreasures] Configuration loaded successfully
```

## 🔒 Permissions Setup

### Default Permissions
By default, all players can find treasures. Configure permissions in your permission plugin:

**Basic Permissions:**
- `infernaltresures.command.help` - Access help command
- `infernaltresures.command.info` - View plugin information

**Admin Permissions:**
- `infernaltresures.command.spawn` - Spawn treasures manually
- `infernaltresures.command.reload` - Reload configuration

## 🚨 Troubleshooting

### Plugin Not Loading
- Verify your server version is 1.20+
- Check Java version is 17+
- Look for error messages in the server console
- Ensure the JAR file is not corrupted

### No Treasures Spawning
- Check the spawn chance in `config.yml`
- Verify block configuration in `blocks.yml`
- Ensure you're mining in supported biomes
- Check player hourly limits

### Console Errors
- Update to the latest version
- Check for plugin conflicts
- Verify all configuration files are valid YAML

## 🔄 Updating

### Update Process
1. Stop your server
2. Replace the old JAR file with the new version
3. Start your server
4. Check the changelog for any configuration changes
5. Update your configuration files if needed

### Configuration Migration
Most updates preserve existing configurations, but always backup your `InfernalTreasures` folder before updating.

## 🎯 Next Steps

After successful installation:
1. Read the [[Configuration Guide](https://claude.ai/chat/Configuration)](Configuration) for detailed customization
2. Explore [[Biome Configuration](https://claude.ai/chat/Biome-Configuration)](Biome-Configuration) to customize loot tables
3. Set up [[Custom Items](https://claude.ai/chat/Item-Customization)](Item-Customization) for unique treasures
4. Configure [[Holograms](https://claude.ai/chat/Hologram-Setup)](Hologram-Setup) for better visual feedback

## 💡 Performance Tips

- Start with lower spawn chances (5-10%) for busy servers
- Use block-specific chances to reduce processing load
- Consider shorter despawn times for high-traffic areas
- Monitor server performance after installation

---

Need help? Check our [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) page or create an issue on [[GitHub](https://github.com/ItzRenzo/InfernalTresures/issues)](https://github.com/ItzRenzo/InfernalTresures/issues).