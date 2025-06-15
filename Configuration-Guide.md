# Configuration Guide

InfernalTreasures offers extensive customization options through multiple configuration files. This guide covers all the main configuration options and how to use them effectively.

## 📁 Configuration Files Overview

InfernalTreasures uses several configuration files:

- **`config.yml`** - Main plugin settings
- **`blocks.yml`** - Block-specific treasure chances
- **`holograms.yml`** - Hologram display settings
- **`biomes/`** - Individual biome loot tables

## ⚙️ Main Configuration (config.yml)

### Basic Treasure Settings

```yaml
treasure:
  spawn-chance: 15              # Base chance (0-100%) of finding treasure
  effects:
    sound: true                 # Play sound when treasure is found
    particles: true             # Show particles when treasure is found
    announce-finds: true        # Announce rare finds to all players
  hourly-limit: 50             # Max treasures per player per hour (0 = unlimited)
  despawn-times:               # Time before treasures auto-despawn (minutes)
    common: 5
    rare: 7
    epic: 10
    legendary: 15
    mythic: 20
```

### Effect Configuration

```yaml
effects:
  sounds:
    treasure-found: "ENTITY_PLAYER_LEVELUP"    # Sound when treasure is discovered
    treasure-opened: "BLOCK_CHEST_OPEN"       # Sound when treasure is opened
    rare-find: "UI_TOAST_CHALLENGE_COMPLETE"  # Sound for rare treasure finds
  particles:
    enabled: true
    type: "SPELL_WITCH"                       # Particle type around treasures
    count: 10                                 # Number of particles
    radius: 2.0                               # Particle spawn radius
```

### Announcement Settings

```yaml
announcements:
  enabled-rarities:
    common: false               # Don't announce common finds
    rare: false                 # Don't announce rare finds
    epic: true                  # Announce epic finds
    legendary: true             # Announce legendary finds
    mythic: true                # Announce mythic finds
  format: "&6[InfernalTreasures] &f{player} &7found a &{color}{rarity} &7treasure in &e{biome}&7!"
```

### Debug and Performance

```yaml
debug:
  enabled: false                # Enable debug logging
  verbose: false                # Extra verbose logging
  
performance:
  async-processing: true        # Process treasure generation asynchronously
  max-treasures-per-chunk: 3    # Limit treasures per chunk
  cleanup-interval: 300         # Cleanup interval in seconds (5 minutes)
```

## 🧱 Block Configuration (blocks.yml)

Configure which blocks can spawn treasures and their individual chances:

```yaml
block-specific-chances:
  enabled: true                 # Use block-specific chances
  fallback-chance: 1.0          # Chance for unconfigured blocks
  debug: false                  # Debug logging for block events

blocks:
  STONE:
    COMMON: 2.0
    RARE: 0.5
    EPIC: 0.1
    LEGENDARY: 0.02
    MYTHIC: 0.005
  DEEPSLATE:
    COMMON: 1.8
    RARE: 0.6
    EPIC: 0.15
    LEGENDARY: 0.03
    MYTHIC: 0.01
  COAL_ORE:
    COMMON: 3.0
    RARE: 1.0
    EPIC: 0.2
    LEGENDARY: 0.05
    MYTHIC: 0.01
  DIAMOND_ORE:
    COMMON: 5.0
    RARE: 2.0
    EPIC: 0.8
    LEGENDARY: 0.3
    MYTHIC: 0.1
```

### Block Groups

You can define block groups for easier management:

```yaml
block-groups:
  stone-variants:
    - STONE
    - COBBLESTONE
    - STONE_BRICKS
    - DEEPSLATE
  ores:
    - COAL_ORE
    - IRON_ORE
    - GOLD_ORE
    - DIAMOND_ORE
    - EMERALD_ORE

# Apply group settings
group-chances:
  stone-variants:
    COMMON: 1.5
    RARE: 0.3
  ores:
    COMMON: 4.0
    RARE: 1.5
    EPIC: 0.5
```

## 🏷️ Hologram Configuration (holograms.yml)

Customize the floating text that appears above treasures:

```yaml
holograms:
  enabled: true
  enabled-rarities:
    common: false               # Hide holograms for common treasures
    rare: true
    epic: true
    legendary: true
    mythic: true
  
  settings:
    height: 1.5                 # Height above barrel
    visible-distance: 16        # Distance players can see holograms
    update-interval: 20         # Update interval in ticks
    
  formats:
    common: "&7[Common Treasure]"
    rare: "&9[Rare Treasure]"
    epic: "&5[Epic Treasure]"
    legendary: "&6[Legendary Treasure]"
    mythic: "&c[Mythic Treasure]"
    
  animations:
    enabled: true
    type: "BOUNCE"              # BOUNCE, ROTATE, PULSE, STATIC
    speed: 2.0                  # Animation speed multiplier
```

## 🎨 Rarity Configuration

Customize the rarity system:

```yaml
rarities:
  common:
    name: "Common"
    color: "&7"
    weight: 45                  # Relative weight for random selection
    min-items: 1
    max-items: 3
    hologram-color: "&7"
    
  rare:
    name: "Rare"
    color: "&9"
    weight: 30
    min-items: 2
    max-items: 4
    hologram-color: "&9"
    
  epic:
    name: "Epic"
    color: "&5"
    weight: 15
    min-items: 3
    max-items: 5
    hologram-color: "&5"
    
  legendary:
    name: "Legendary"
    color: "&6"
    weight: 8
    min-items: 4
    max-items: 6
    hologram-color: "&6"
    
  mythic:
    name: "Mythic"
    color: "&c"
    weight: 2
    min-items: 5
    max-items: 8
    hologram-color: "&c"
```

## 🌍 World Configuration

Configure treasure spawning per world:

```yaml
worlds:
  enabled-worlds:
    - world
    - world_nether
    - world_the_end
    
  world-specific-chances:
    world:
      multiplier: 1.0           # Normal spawn rates
    world_nether:
      multiplier: 1.5           # 50% higher spawn rates in Nether
    world_the_end:
      multiplier: 0.5           # 50% lower spawn rates in End
      
  disabled-biomes:             # Disable treasures in specific biomes
    - DEEP_OCEAN
    - VOID
```

## 📊 Statistics Configuration

Track treasure statistics:

```yaml
statistics:
  enabled: true
  track-individual-players: true
  track-global-stats: true
  
  database:
    type: "SQLite"              # SQLite or MySQL
    file: "treasures.db"        # For SQLite
    # MySQL settings (if using MySQL)
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "user"
    password: "pass"
```

## 🛠️ Advanced Settings

### Custom Treasure Barrels

```yaml
treasure-barrels:
  material: BARREL             # Block type for treasure containers
  custom-name: "&6Treasure Chest"
  particle-effects:
    enabled: true
    type: "SPELL_WITCH"
    interval: 40               # Ticks between particle spawns
  
  inventory:
    title: "&6Treasure Chest"
    size: 27                   # Inventory size (9, 18, 27, 36, 45, 54)
    fill-empty-slots: false    # Fill empty slots with barriers
```

### Integration Settings

```yaml
integrations:
  vault:
    enabled: true              # Use Vault for economy integration
    
  placeholderapi:
    enabled: true              # Support PlaceholderAPI placeholders
    
  worldguard:
    enabled: true              # Respect WorldGuard regions
    require-build-permission: true
```

## 🔄 Reloading Configuration

After making changes to configuration files, you can reload them without restarting:

```
/treasure reload
```

This will reload all configuration files and apply changes immediately.

## ⚠️ Configuration Validation

InfernalTreasures validates your configuration on startup and reload. Common validation errors:

- **Invalid YAML syntax**: Check for proper indentation and quotes
- **Invalid material names**: Ensure all materials exist in your server version
- **Invalid percentages**: Keep values between 0-100 for percentages
- **Missing required fields**: Ensure all required configuration sections exist

## 💡 Configuration Tips

1. **Start Simple**: Begin with default settings and gradually customize
2. **Backup Regularly**: Always backup configurations before major changes
3. **Test Changes**: Use `/treasure spawn` to test new configurations
4. **Monitor Performance**: Watch server performance after changing spawn rates
5. **Use Comments**: Add comments to remember why you made specific changes

## 🎯 Common Configuration Patterns

### High-Risk, High-Reward Mining
```yaml
blocks:
  DIAMOND_ORE:
    LEGENDARY: 5.0
    MYTHIC: 2.0
  ANCIENT_DEBRIS:
    MYTHIC: 10.0
```

### Balanced Casual Play
```yaml
treasure:
  spawn-chance: 8
  hourly-limit: 30
```

### Competitive Server Setup
```yaml
announcements:
  enabled-rarities:
    epic: true
    legendary: true
    mythic: true
statistics:
  enabled: true
  track-individual-players: true
```

---

Need help with configuration? Check our [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) page or view example configurations in our [[GitHub repository](https://github.com/ItzRenzo/InfernalTresures)](https://github.com/ItzRenzo/InfernalTresures).