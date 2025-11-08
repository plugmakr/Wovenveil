# Echo System — Wolvenveil Design Document

## Overview
In *Wolvenveil*, death is not a simple reset — it creates a rift in the Veil.  
When a player dies, an **Echo** is born: a spectral fragment of their soul that wanders the world.  
The Echo is not stationary. It remembers *you* — your habits, your route, your unfinished battle — and moves based on that memory.

---

## 🎮 Gameplay Flow
1. **Death Event**
   - On death, the player drops their **corpse marker** (loot container) at the death location.  
   - An **Echo entity** spawns nearby, imbued with the player’s diminished energy (HP/Mana/Stamina penalties applied).

2. **Echo Behavior**
   - The Echo **wanders** within a radius tied to emotional state (how you died).
     - If you died in fear → it flees from enemies.  
     - If you died in anger → it attacks nearby creatures.  
     - If you died in peace → it drifts aimlessly.  
   - Echoes emit faint howls or spectral trails, visible with a special item or ability (e.g. *Veil Sight*).

3. **Recovery Options**
   - **Loot Retrieval:** reclaim your dropped gear at the death marker.  
   - **Echo Reclaim:** locate your wandering Echo to restore your full HP, Mana, and other diminished stats.  
     - If you fail to recover your Echo within a certain time, it **fades**, and permanent minor corruption sets in.  
     - Killing your Echo (by choice or accident) grants partial resources but deeper Veil corruption.

4. **Risk vs Reward**
   - Recovering an Echo deep in a storm or enemy zone adds tension.  
   - Some Echoes can merge with storm entities, creating hostile “Lost Echo” minibosses for you to face later.

---

## 🌩️ Narrative & Lore Hooks
- **“The Echoes remember the storm.”**  
  Each death leaves behind an imprint that slightly shifts world instability — making the Veil stronger or weaker depending on how many unclaimed Echoes exist.  
- Echoes can occasionally whisper forgotten lore or reveal secrets about past lives — integrating story into the death mechanic.

---

## ⚙️ Technical Notes
- **Implementation Path:**  
  - Use existing Veloren respawn hooks to trigger an `EchoEntity`.  
  - Assign it a `wander_behavior` AI state with death-context modifiers.  
  - Connect to `PlayerSoulData` for stat recovery and corruption tracking.  
- **Server-Side Tracking:**  
  - Each Echo exists for X minutes of playtime or until reclaimed.  
  - Server cleans up expired Echoes with a fade animation and environmental pulse effect (tiny storm shockwave).  
- **Visual FX:**  
  - Semi-transparent body model.  
  - Blue-white particle trails.  
  - Occasional distortion shimmer when near storm energy.

---

## 🧠 Future Expansions
- **Echo Fusion:** absorb your Echo for temporary buffs or passive abilities.  
- **Echo Theft:** other players can capture unclaimed Echoes for rare materials or buffs.  
- **Echo Memory System:** viewing old deaths to learn secrets, unlock past skills, or retrace journeys.  
- **Corruption Meter:** too many unclaimed Echoes link you to the storm permanently.

---

> *“When we die, the storm remembers.  
>  And sometimes, it answers.”*
