# Configuration

HotSwap’s behavior is driven by a single JSON5 file—**`config/hotswap.json5`**—which is generated on first run. Because it’s JSON5, you can include comments, trailing commas, and unquoted keys for easier editing.

---

## `hotswap.json5` Schema

```json5
{
  // Enable or disable logging of HotSwap’s decisions
  logLevel: "INFO",               // "OFF" | "ERROR" | "WARN" | "INFO" | "DEBUG"

  // Global enable switch
  enabled: true,                  // true = HotSwap active; false = completely disabled

  actions: {
    mine: {
      enabled: true,              // per‑action toggle
      // Which tag groups to consider when mining
      tags: [
        "#minecraft:mineable/pickaxe",
        "#minecraft:mineable/shovel",
        "#minecraft:mineable/axe",
      ],
      // In what order to prefer matches (first match wins)
      priorityOrder: [
        "#minecraft:mineable/pickaxe",
        "#minecraft:mineable/shovel",
        "#minecraft:mineable/axe",
      ],
      blacklist: [
        // Any items here (by ID) will be skipped even if their tags match
        // "minecraft:diamond_pickaxe",
      ],
      cooldownMs: 200,            // minimum gap between swaps for mining
    },

    attack: {
      enabled: true,
      tags: [
        "#minecraft:combat/sword",
        "#minecraft:combat/axe",
        "#minecraft:combat/hoe",
      ],
      priorityOrder: [
        "#minecraft:combat/sword",
        "#minecraft:combat/axe",
        "#minecraft:combat/hoe",
      ],
      blacklist: [],
      cooldownMs: 150,            // minimum gap between swaps for combat
    },

    // You can add custom actions here, e.g. "dig", "harvest", etc.
  },

  // Fallback behavior if no candidate tool is found:
  // "NONE" = don’t swap; "PREVIOUS" = revert to prior held item
  fallback: "NONE",
}
````

---

## Tag Overrides

If you need HotSwap to recognize custom tags or override vanilla behavior:

1. **Add your own tags** under an action’s `tags` list:

   ```json5
   mine: {
     tags: [
       "#minecraft:mineable/pickaxe",
       "#my_mod:custom_hammer_tag",
     ],
     priorityOrder: [
       "#my_mod:custom_hammer_tag",
       "#minecraft:mineable/pickaxe",
     ],
   }
   ```

2. **Override vanilla priorities** by reordering or removing entries in `priorityOrder`.

3. **Blacklist specific items** (by their resource ID) to prevent HotSwap from ever selecting them:

   ```json5
   attack: {
     blacklist: [
       "minecraft:wooden_sword",
       "my_mod:broken_blade",
     ],
   }
   ```

---

## Advanced Settings

* **`logLevel`**
  Controls the verbosity of HotSwap’s console output. Use `"DEBUG"` to see every decision, or `"OFF"` to silence logs entirely.

* **`cooldownMs`**
  Prevents rapid re‑swapping during jittery input. You can tune each action’s cooldown independently.

* **Global `enabled` toggle**
  Instantly disable HotSwap without removing the mod JAR.

* **Fallback behavior**

  * `NONE`: If no valid tool is found, HotSwap leaves your hand unchanged.
  * `PREVIOUS`: If your previous tool was stored, it will swap back to that when no candidates remain.

* **Custom Actions**
  You can define additional actions (e.g. `harvest`, `dig`) by copying one of the existing blocks under `actions` and adjusting its tags and priorities.
