# Commands and Permissions

This page provides a complete reference for all InfernalTreasures commands and their associated permissions.

## 📝 Command Reference

### Basic Commands

#### `/treasure help`
**Description**: Display help information and available commands  
**Permission**: `infernaltresures.command.help`  
**Usage**: `/treasure help [command]`  
**Aliases**: `/treasure ?`, `/itreasure help`

**Examples**:
```
/treasure help                    # Show all commands
/treasure help spawn             # Show help for spawn command
```

#### `/treasure info`
**Description**: Display plugin information and statistics  
**Permission**: `infernaltresures.command.info`  
**Usage**: `/treasure info`  
**Aliases**: `/treasure version`, `/itreasure info`

**Output includes**:
- Plugin version
- Server compatibility
- Total treasures found
- Active treasure count
- Configuration status

### Administrative Commands

#### `/treasure spawn`
**Description**: Manually spawn a treasure at your location  
**Permission**: `infernaltresures.command.spawn`  
**Usage**: `/treasure spawn [rarity] [biome]`  
**Aliases**: `/itreasure spawn`

**Parameters**:
- `[rarity]` - Optional: common, rare, epic, legendary, mythic
- `[biome]` - Optional: spawn treasure with specific biome loot

**Examples**:
```
/treasure spawn                   # Spawn random rarity treasure
/treasure spawn legendary         # Spawn legendary treasure
/treasure spawn epic ocean        # Spawn epic treasure with ocean loot
```

#### `/treasure reload`
**Description**: Reload all configuration files  
**Permission**: `infernaltresures.command.reload`  
**Usage**: `/treasure reload [config]`  
**Aliases**: `/itreasure reload`

**Parameters**:
- `[config]` - Optional: specific config to reload (main, blocks, biomes, holograms)

**Examples**:
```
/treasure reload                  # Reload all configurations
/treasure reload blocks          # Reload only block configuration
/treasure reload biomes          # Reload biome loot tables
```

### Statistics Commands

#### `/treasure stats`
**Description**: View treasure statistics  
**Permission**: `infernaltresures.command.stats`  
**Usage**: `/treasure stats [player] [timeframe]`  
**Aliases**: `/itreasure stats`

**Parameters**:
- `[player]` - View stats for specific player (requires admin permission)
- `[timeframe]` - daily, weekly, monthly, all

**Examples**:
```
/treasure stats                   # Your personal stats
/treasure stats daily            # Your stats for today
/treasure stats PlayerName       # Another player's stats (admin only)
```

#### `/treasure leaderboard`
**Description**: View treasure finding leaderboard  
**Permission**: `infernaltresures.command.leaderboard`  
**Usage**: `/treasure leaderboard [timeframe] [page]`  
**Aliases**: `/treasure top`, `/itreasure leaderboard`

**Examples**:
```
/treasure leaderboard            # Overall leaderboard
/treasure leaderboard weekly     # Weekly leaderboard
/treasure top monthly 2          # Monthly leaderboard page 2
```

### Debug Commands

#### `/treasure debug`
**Description**: Debug commands for troubleshooting  
**Permission**: `infernaltresures.command.debug`  
**Usage**: `/treasure debug <action>`  
**Aliases**: `/itreasure debug`

**Debug Actions**:
- `toggle` - Toggle debug mode
- `biome` - Show current biome information
- `block` - Show block under cursor information
- `chances` - Show treasure chances for current location
- `cleanup` - Force cleanup of expired treasures

**Examples**:
```
/treasure debug toggle           # Enable/disable debug mode
/treasure debug biome           # Show current biome
/treasure debug chances         # Show spawn chances here
```

#### `/treasure give`
**Description**: Give treasure items directly to players  
**Permission**: `infernaltresures.command.give`  
**Usage**: `/treasure give <player> <item> [amount]`  
**Aliases**: `/itreasure give`

**Examples**:
```
/treasure give Steve diamond 5   # Give 5 diamonds to Steve
/treasure give @a emerald 1      # Give 1 emerald to all players
```

## 🔒 Permission System

### Permission Nodes

#### Basic Permissions
- **`infernaltresures.find`** - Allow player to find treasures (default: true)
- **`infernaltresures.open`** - Allow player to open treasure barrels (default: true)
- **`infernaltresures.command.help`** - Access to help command (default: true)
- **`infernaltresures.command.info`** - Access to info command (default: true)

#### Player Commands
- **`infernaltresures.command.stats`** - View personal statistics (default: true)
- **`infernaltresures.command.leaderboard`** - View leaderboards (default: true)

#### Administrative Permissions
- **`infernaltresures.command.spawn`** - Spawn treasures manually (default: op)
- **`infernaltresures.command.reload`** - Reload configurations (default: op)
- **`infernaltresures.command.debug`** - Access debug commands (default: op)
- **`infernaltresures.command.give`** - Give treasure items (default: op)
- **`infernaltresures.admin`** - All administrative permissions (default: op)

#### Special Permissions
- **`infernaltresures.bypass.limit`** - Bypass hourly treasure limits (default: false)
- **`infernaltresures.bypass.cooldown`** - Bypass treasure finding cooldowns (default: false)
- **`infernaltresures.multiplier.2x`** - 2x treasure finding chance (default: false)
- **`infernaltresures.multiplier.3x`** - 3x treasure finding chance (default: false)
- **`infernaltresures.stats.others`** - View other players' statistics (default: op)

#### Rarity-Specific Permissions
- **`infernaltresures.find.common`** - Find common treasures (default: true)
- **`infernaltresures.find.rare`** - Find rare treasures (default: true)
- **`infernaltresures.find.epic`** - Find epic treasures (default: true)
- **`infernaltresures.find.legendary`** - Find legendary treasures (default: true)
- **`infernaltresures.find.mythic`** - Find mythic treasures (default: true)

### Permission Groups

#### Default Player Group
```yaml
permissions:
  - infernaltresures.find
  - infernaltresures.open
  - infernaltresures.command.help
  - infernaltresures.command.info
  - infernaltresures.command.stats
  - infernaltresures.command.leaderboard
  - infernaltresures.find.*
```

#### VIP Player Group
```yaml
permissions:
  - infernaltresures.*           # All basic permissions
  - infernaltresures.multiplier.2x
  - infernaltresures.bypass.cooldown
```

#### Administrator Group
```yaml
permissions:
  - infernaltresures.*           # All permissions
  - infernaltresures.admin
```

## 🎯 Command Usage Examples

### For Players

**Check your treasure statistics**:
```
/treasure stats
```

**View help for a specific command**:
```
/treasure help spawn
```

**Check the treasure leaderboard**:
```
/treasure leaderboard weekly
```

### For Administrators

**Spawn test treasures**:
```
/treasure spawn mythic          # Spawn mythic treasure
/treasure spawn common desert   # Spawn common treasure with desert loot
```

**Reload specific configurations**:
```
/treasure reload blocks         # After modifying blocks.yml
/treasure reload biomes         # After modifying biome files
```

**Debug treasure spawning**:
```
/treasure debug toggle          # Enable debug mode
/treasure debug chances         # Check spawn chances at current location
/treasure debug cleanup         # Force cleanup expired treasures
```

## 🛠️ Permission Manager Examples

### LuckPerms Examples

**Give player basic permissions**:
```
/lp user PlayerName permission set infernaltresures.find true
/lp user PlayerName permission set infernaltresures.command.stats true
```

**Create VIP group with bonus chances**:
```
/lp creategroup treasurevip
/lp group treasurevip permission set infernaltresures.multiplier.2x true
/lp group treasurevip permission set infernaltresures.bypass.cooldown true
/lp user PlayerName parent add treasurevip
```

**Give admin permissions**:
```
/lp user AdminName permission set infernaltresures.admin true
```

### PermissionsEx Examples

**Set player permissions**:
```
/pex user PlayerName add infernaltresures.find
/pex user PlayerName add infernaltresures.command.stats
```

**Create admin group**:
```
/pex group admin add infernaltresures.admin
```

## 🚫 Command Restrictions

### Cooldowns
Some commands have built-in cooldowns to prevent spam:
- `/treasure spawn` - 5 seconds (configurable)
- `/treasure stats` - 3 seconds
- `/treasure debug chances` - 10 seconds

### Rate Limiting
Administrative commands are rate-limited:
- Maximum 10 `/treasure spawn` commands per minute
- Maximum 5 `/treasure reload` commands per minute

### World Restrictions
Commands can be restricted by world in the configuration:
```yaml
commands:
  disabled-worlds:
    - creative_world
    - lobby
  world-specific-commands:
    spawn: [world, world_nether]
    stats: [world]
```

## 💡 Tips for Server Owners

1. **Start Restrictive**: Begin with minimal permissions and add as needed
2. **Use Groups**: Create permission groups for different player tiers
3. **Monitor Usage**: Track command usage to identify potential abuse
4. **Regular Cleanup**: Use debug cleanup commands regularly on busy servers
5. **Document Changes**: Keep track of permission changes for troubleshooting

## 🔧 Custom Command Aliases

You can create custom aliases in your