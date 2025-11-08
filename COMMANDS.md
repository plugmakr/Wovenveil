# Veloren Server Commands Reference

## Public Commands (Available to All Players)

### Social & Communication
- `/tell <player> <message>` - Send a private message to a player
- `/say <message>` - Say something in local chat
- `/group` - View group information
- `/group invite <player>` - Invite a player to your group
- `/group kick <player>` - Kick a player from your group
- `/group leave` - Leave your current group
- `/group promote <player>` - Promote a player to group leader
- `/faction` - View faction information
- `/join_faction <faction>` - Join a faction

### Player Info & Navigation
- `/alias <name>` - Set your character alias
- `/players` - List all online players
- `/version` - Show server version
- `/motd` - Show message of the day
- `/location` - Show your current location
- `/waypoint` - Display your current coordinates

### Gameplay
- `/respawn` - Respawn at your waypoint
- `/kit` - Get a starter kit (if available)

---

## Admin Commands (Require Admin Permissions)

### Player Management
- `/adminify <player>` - Give admin rights to a player
- `/kick <player> [reason]` - Kick a player from the server
- `/ban <player> <reason>` - Ban a player
- `/ban_ip <ip> <reason>` - Ban an IP address
- `/unban <player>` - Unban a player
- `/unban_ip <ip>` - Unban an IP address
- `/ban_log` - View ban log
- `/whitelist <add|remove> <player>` - Manage server whitelist
- `/disconnect_all_players` - Disconnect all players

### Teleportation & Movement
- `/tp <x> <y> <z>` - Teleport to coordinates
- `/tp <player>` - Teleport to a player
- `/goto <site_name>` - Teleport to a named site
- `/goto_rand` - Teleport to a random location
- `/jump <x> <y> <z>` - Jump to coordinates (relative)
- `/rtsim_tp <npc_id>` - Teleport to an rtsim NPC

### Spawning & Entities
- `/spawn <entity_config> [amount] [ai] [scale]` - Spawn an entity
- `/airship` - Spawn an airship
- `/campfire` - Spawn a campfire
- `/dummy` - Spawn a training dummy
- `/ship` - Spawn a ship
- `/portal <x> <y> <z> [no_aggro] [buildup_time]` - Create a portal to coordinates
- `/wiring` - Spawn wiring objects
- `/make_npc <npc_type>` - Convert target to NPC
- `/into_npc` - Convert yourself into an NPC

### World Modification
- `/make_block <block_type>` - Place a block at your location
- `/make_sprite <sprite_type>` - Place a sprite at your location
- `/make_volume <volume_type>` - Create a volume
- `/build` - Toggle build mode
- `/permit_build <player>` - Allow a player to build
- `/revoke_build <player>` - Revoke build permission from a player
- `/revoke_build_all` - Revoke all build permissions
- `/clear_persisted_terrain` - Clear persisted terrain changes
- `/reload_chunks` - Reload chunks around you

### Player Modification
- `/health <amount>` - Set health (or target's health)
- `/poise <amount>` - Set poise
- `/body <body_type>` - Change body type
- `/set_body_type <body_type>` - Set specific body type
- `/scale <scale>` - Change size scale
- `/skill_point <skill_tree> <amount>` - Give skill points
- `/skill_preset <preset>` - Apply skill preset
- `/give_item <item> [amount]` - Give item to player
- `/drop_all` - Drop all items
- `/repair_equipment` - Repair all equipment
- `/reset_recipes` - Reset crafting recipes

### Combat & Effects
- `/kill [player]` - Kill yourself or target player
- `/kill_npcs` - Kill all NPCs in range
- `/buff <buff_type> [duration] [strength]` - Apply a buff
- `/aura <aura_type> [duration] [radius] [target]` - Create an aura
- `/explosion <radius>` - Create an explosion
- `/death_effect <effect>` - Set death effect
- `/outcome <outcome_type>` - Trigger an outcome effect
- `/lightning` - Summon lightning

### World & Environment
- `/time <time>` - Set time of day (0-86400 seconds)
- `/time_scale <scale>` - Set time scale multiplier
- `/weather_zone <weather> <radius> <time>` - Create weather zone
- `/safezone <range>` - Create a safezone
- `/region` - Show current region info
- `/site` - Show current site info
- `/world` - Show world info
- `/area_add <name>` - Add an area
- `/area_list` - List all areas
- `/area_remove <name>` - Remove an area

### Advanced Admin
- `/battlemode [on|off]` - Toggle battlemode
- `/battlemode_force <player>` - Force battlemode on player
- `/server_physics <on|off>` - Toggle server-side physics
- `/object <object_type>` - Spawn an object
- `/light <r> <g> <b> <strength> [animated]` - Create a light source
- `/remove_lights` - Remove all lights
- `/lantern <strength> <r> <g> <b>` - Modify lantern
- `/gizmos` - Toggle gizmos
- `/gizmos_range <range>` - Set gizmos range
- `/debug_column` - Show debug column info
- `/debug_ways` - Show debug waypoint info
- `/spot` - Show spot info

### RTSim (Real-Time Simulation)
- `/rtsim_info` - Show rtsim information
- `/rtsim_npc <npc_id>` - Get info about rtsim NPC
- `/rtsim_purge` - Purge rtsim data
- `/rtsim_chunk` - Show rtsim chunk info

### Mounts & Tethering
- `/mount <entity>` - Mount an entity
- `/dismount` - Dismount
- `/tether <player>` - Tether to a player
- `/destroy_tethers` - Destroy all tethers

### Miscellaneous
- `/sudo <player> <command>` - Execute command as another player
- `/say <message>` - Broadcast message as server
- `/set_motd <message>` - Set message of the day
- `/set_waypoint` - Set your waypoint to current location
- `/create_location <name>` - Create a named location
- `/delete_location <name>` - Delete a named location

---

## Command Tips

1. **Tab Completion**: Most commands support tab completion for player names and entity types
2. **Target vs Self**: Many commands work on yourself by default, or on a target if specified
3. **Coordinates**: Use `/waypoint` to see your current position before teleporting
4. **Permissions**: All admin commands are currently enabled for all users on this server
5. **Help**: Type `/help <command>` to see detailed help for any command

---

## Common Use Cases

### Building a Sky City
```bash
/waypoint                    # Get current coordinates
/tp <x> <y> 500             # Go 500 blocks up
/build                       # Enable build mode
/portal <x> <y> <ground_z>  # Create return portal
```

### Testing Combat
```bash
/dummy                       # Spawn training dummy
/health 999999              # Set high health
/buff invincibility 999     # Become invincible
```

### Quick Travel
```bash
/goto <site_name>           # Teleport to town/dungeon
/tp <player>                # Teleport to friend
/portal <x> <y> <z>         # Create permanent portal
```
