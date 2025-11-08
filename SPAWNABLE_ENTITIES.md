# Veloren Spawnable Entities Reference

## NPC Types (Use with `/spawn` command)

### Basic NPCs
These are the main NPC categories that can be spawned:

- `humanoid` - Random humanoid NPC
- `wolf` - Wolf (medium quadruped)
- `pig` - Pig (small quadruped)
- `duck` - Duck (medium bird)
- `phoenix` - Phoenix (large bird)
- `clownfish` - Clownfish (small fish)
- `marlin` - Marlin (medium fish)
- `ogre` - Ogre (large biped)
- `gnome` - Gnome (small biped)
- `archaeos` - Archaeos (theropod dinosaur)
- `stonegolem` - Stone Golem
- `reddragon` - Red Dragon
- `crocodile` - Crocodile (low quadruped)
- `tarantula` - Tarantula (arthropod)
- `crab` - Crab (crustacean)

### Spawn Command Format
```bash
/spawn <entity_type> [amount] [ai] [scale]
```

**Examples:**
```bash
/spawn wolf                  # Spawn 1 wolf with AI
/spawn humanoid 5            # Spawn 5 humanoids
/spawn reddragon 1 true 2.0  # Spawn a 2x sized dragon with AI
/spawn stonegolem 3 false    # Spawn 3 golems without AI
```

---

## Entity Configs

Veloren uses entity config files located in `assets/common/entity/`. These provide detailed entity specifications including:
- Body type and appearance
- Loot tables
- AI behavior
- Equipment/loadout
- Stats and abilities

### Using Entity Configs
```bash
/spawn <config_path>
```

**Example config paths:**
- `common.entity.wild.aggressive.cave_troll`
- `common.entity.wild.peaceful.deer`
- `common.entity.dungeon.tier-5.cultist_warlock`
- `common.entity.spot.gnarling.chieftain`

To see all available entity configs, check the `assets/common/entity/` directory in the Veloren installation.

---

## Special Spawns

### Structures & Objects
- `/airship` - Spawn an airship
- `/ship` - Spawn a ship
- `/campfire` - Spawn a campfire
- `/dummy` - Spawn a training dummy
- `/wiring` - Spawn wiring objects

### Portals & Teleporters
```bash
/portal <x> <y> <z> [no_aggro] [buildup_time]
```
Creates a magical portal to the specified coordinates.

**Example:**
```bash
/portal 100 200 500 false 5  # Portal to sky city, 5 second buildup
```

---

## Body Types

When using `/body` command, you can transform into different creature types:

### Humanoid Variants
- Different species (human, orc, elf, dwarf, undead, danari)
- Male/Female variants
- Customizable appearance

### Animal Bodies
- **Quadruped Small**: pig, boar, jackalope, sheep, cat, etc.
- **Quadruped Medium**: wolf, bear, deer, horse, cattle, etc.
- **Quadruped Low**: crocodile, alligator, salamander, monitor, etc.
- **Bird Medium**: duck, chicken, goose, peacock, eagle, etc.
- **Bird Large**: phoenix, cockatrice, roc, etc.
- **Fish Small**: clownfish, piranha, etc.
- **Fish Medium**: marlin, octopus, etc.

### Monster Bodies
- **Biped Large**: ogre, cyclops, wendigo, troll, dullahan, etc.
- **Biped Small**: gnome, mandragora, kappa, etc.
- **Theropod**: archaeos, odonto, ntouka, etc.
- **Dragon**: various dragon types
- **Golem**: stone golem, wood golem, etc.
- **Arthropod**: tarantula, blackwidow, antlion, etc.
- **Crustacean**: crab, lobster, etc.

---

## Spawn Examples for Sky City

### Guards & NPCs
```bash
/spawn humanoid 10           # Spawn 10 random humanoids
/make_npc humanoid          # Convert to friendly NPC
```

### Decorative Creatures
```bash
/spawn duck 5               # Peaceful ducks
/spawn phoenix 1 true 1.5   # Large phoenix
/spawn pig 3                # Farm animals
```

### Guardians
```bash
/spawn stonegolem 2 true    # Stone golem guards
/spawn wolf 4 true          # Wolf pack
```

### Boss/Challenge
```bash
/spawn reddragon 1 true 3.0 # Huge dragon boss
/spawn ogre 5 true 1.5      # Ogre squad
```

---

## Advanced Spawning

### Entity Config Structure
Entity configs are RON files that define:
```ron
EntityConfig(
    body: RandomWith("humanoid"),
    alignment: Alignment(Enemy),
    loot: LootTable("common.loot_tables.creature.humanoid.bandit"),
    inventory: (
        loadout: FromBody,
        items: [
            (1, "common.items.weapons.sword.iron-0"),
        ],
    ),
    meta: [],
)
```

### Finding Entity Configs
Browse `assets/common/entity/` for available configs:
- `wild/` - Wildlife (peaceful and aggressive)
- `dungeon/` - Dungeon-specific enemies
- `spot/` - Special encounter enemies
- `manifestation/` - Magical entities

### Custom Spawning
You can reference any entity config file:
```bash
/spawn common.entity.wild.aggressive.ogre
/spawn common.entity.dungeon.tier-3.minotaur
```

---

## Tips

1. **AI Toggle**: Set `ai` parameter to `false` for stationary decorative NPCs
2. **Scaling**: Use scale parameter (0.5 to 5.0) to create variety
3. **Alignment**: Use `/faction` to set NPC alignment after spawning
4. **Persistence**: Spawned entities may despawn on server restart
5. **Performance**: Limit spawns to avoid server lag (max ~50 entities per area)

---

## Quick Reference Table

| Command | Purpose | Example |
|---------|---------|---------|
| `/spawn <type>` | Spawn basic NPC | `/spawn wolf` |
| `/spawn <type> <n>` | Spawn multiple | `/spawn humanoid 5` |
| `/spawn <type> <n> <ai>` | Control AI | `/spawn pig 3 false` |
| `/spawn <type> <n> <ai> <scale>` | Custom size | `/spawn dragon 1 true 2.0` |
| `/airship` | Spawn airship | `/airship` |
| `/dummy` | Training dummy | `/dummy` |
| `/portal <x> <y> <z>` | Create portal | `/portal 0 0 500` |

---

## Entity Categories by Use

### **Peaceful/Decorative**
- pig, duck, deer, sheep, cat, chicken

### **Hostile/Combat**
- wolf, bear, ogre, troll, dragon, tarantula

### **Aquatic**
- clownfish, marlin, octopus, crocodile

### **Flying**
- phoenix, eagle, bat, dragon

### **Magical/Fantasy**
- golem, dragon, phoenix, wendigo

### **Humanoid**
- humanoid (random), specific species via configs
