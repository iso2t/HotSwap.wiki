# Usage Guide

This guide shows how HotSwap picks the right tool for you, with examples for both mining and combat, and explains how to tweak its behavior.

---

## Automatic Tool Selection

HotSwap hooks into Minecraft’s block‐break and entity‐attack events. When you start mining or hit an entity, it:

1. **Detects the action**  
   - **Mining**: listens for the block‐break initiation (left‐click and hold).  
   - **Combat**: listens for entity‐attack packets.

2. **Scans your hotbar** for any item whose tags match the action’s tag set.

3. **Ranks matches** by your configured priority order (see Configuration).

4. **Swaps** your held item to the highest‐priority match, then lets the original action proceed.

> ⚡ _Behind the scenes_: HotSwap uses Fabric’s `UseBlockCallback.POST` for mining and `AttackEntityCallback.POST` for combat. It respects client‐side only, so it won’t interfere with serverside mechanics.

---

## Mining Example

1. You approach a stone block.  
2. You click and hold left mouse: HotSwap sees `#minecraft:mineable/pickaxe` on stone.  
3. It scans your hotbar and finds diamond, iron, and wooden pickaxes.  
4. According to default priority (`diamond > iron > stone > wooden`), it selects the diamond pickaxe.  
5. Your hand switches to diamond pickaxe, and the block‐breaking animation proceeds.

```text
[HotSwap] Mining action detected on block: minecraft:stone
[HotSwap] Candidate tools: [diamond_pickaxe, iron_pickaxe, wooden_pickaxe]
[HotSwap] Selected tool: diamond_pickaxe
```

---

## Combat Example

1. You right‐click (attack) a zombie.
2. HotSwap checks for tags under `#minecraft:combat`—by default `sword`, then `axe`.
3. If you have an iron sword and an enchanted axe, it will pick the sword first.
4. Your hand swaps to the sword, and the attack executes.

```text
[HotSwap] Combat action detected on entity: zombie
[HotSwap] Candidate weapons: [iron_sword, diamond_axe]
[HotSwap] Selected weapon: iron_sword
```

---

## Customizing Behavior

HotSwap’s behavior is driven by `hotswap.json5` in your config folder. Here’s a minimal example:

```json5
{
  "actions": {
    "mine": {
      "enabled": true,
      "tags": [
        "#minecraft:mineable/pickaxe",
        "#minecraft:mineable/shovel",
        "#minecraft:mineable/axe"
      ],
      "priorityOrder": [
        "#minecraft:mineable/pickaxe",
        "#minecraft:mineable/shovel",
        "#minecraft:mineable/axe"
      ]
    },
    "attack": {
      "enabled": true,
      "tags": [
        "#minecraft:combat/sword",
        "#minecraft:combat/axe"
      ],
      "priorityOrder": [
        "#minecraft:combat/sword",
        "#minecraft:combat/axe"
      ]
    }
  }
}
```

* **`enabled`**: turn auto‐swap on/off per action.
* **`tags`**: which tag groups to scan in your hotbar.
* **`priorityOrder`**: which tag’s matches take precedence.

### Disabling Per‐Action

To disable auto‐swap for combat:

```json
"attack": {
  "enabled": false,
  …
}
```

### Blacklisting Items

Add a `"blacklist"` array under each action:

```json
"mine": {
  …,
  "blacklist": ["minecraft:diamond_pickaxe"]
}
```

This prevents HotSwap from selecting the diamond pickaxe when mining.

---
