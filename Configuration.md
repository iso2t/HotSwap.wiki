# Configuration

HotSwap’s behavior is driven by a single JSON5 file—**`config/hotswap.json5`**—which is generated on first run. Because it’s JSON5, you can include comments, trailing commas, and unquoted keys for easier editing.

---

## `hotswap.json5` Schema

```json5
{
    // ###################################
    // # Basic configuration for HotSwap #
    // ###################################
    basic:     {
        // Allow swapping while in creative mode.
        allow_in_creative: false,
        // Allow swapping while in adventure mode.
        allow_in_adventure: false,
        // Allow swapping while in survival mode.
        allow_in_survival: true,
        // Allow auto swapping for attacking.
        allow_for_attacking: true,
        // Stay on selected tool.
        keep_last: false
    },
    // ####################################
    // # Action configuration for HotSwap #
    // ####################################
    actions:     {
        // Mining Settings
        mine:         {
            // Enable swapping to a mining tool.
            enabled: true,
            // Which tag groups to consider when performing this action
            tags: [
                "#minecraft:pickaxes",
                "#minecraft:shovels",
                "#minecraft:axes"
            ],
            // In what order to prefer matches (first match wins)
            // This will still use the best tool for breaking the block, but it indicates the fallback if a tool/match does not exist.
            priority_order: [
                "#minecraft:pickaxes",
                "#minecraft:shovels",
                "#minecraft:axes"
            ],
            // Any item IDs to blacklist even if their tags match. IE: "minecraft:diamond_pickaxe" will never be swapped to if enabled in this list.
            tool_blacklist: [],
            // If the block is on this list, the correct tool will not be swapped to. IE: "block.minecraft.diamond_ore" will never be swapped to if it is in this list.
            blacklist: [],
            // Cooldown in ms between swaps for this action.
            cooldown: 0
        },
        // Attacking Settings
        attack:         {
            // Enable swapping to a weapon.
            enabled: true,
            // Allow swapping to an axe when looking for a viable attacking entity.
            allow_axes_for_attacking: true,
            // Which tag groups to consider when performing this action
            tags: [
                "#minecraft:axes",
                "#minecraft:swords",
                "#minecraft:pickaxes",
                "#minecraft:shovels",
                "#minecraft:hoes"
            ],
            // In what order to prefer matches (first match wins)
            priority_order: [
                "#minecraft:axes",
                "#minecraft:swords",
                "#minecraft:pickaxes",
                "#minecraft:shovels",
                "#minecraft:hoes"
            ],
            // Any item IDs to blacklist even if their tags match
            blacklist: [],
            // Cooldown in ms between swaps for this action
            cooldown: 0
        }
    },
    // ####################################
    // # Armor configuration for HotSwap #
    // ####################################
    armor:     {
        // Enable armor swapping.
        enabled: true,
        // Enable swapping to elytra.
        // This behavior is only valid if an elytra is worn and the player has an elytra in their inventory.
        allow_elytra: true,
        // Swap armor when it breaks/low durability.
        // If set to LOW_DURABILITY, it will swap to the best first match with a higher durability.
        // Possible values: "BREAK" | "LOW_DURABILITY"
        armor_swap_behavior: "BREAK",
        // Which tag groups to consider when swapping armor.
        // Order does not matter.
        tags: [
            "#minecraft:armor",
            "#minecraft:chestplates",
            "#minecraft:leggings",
            "#minecraft:boots",
            "#minecraft:helmets",
            "#minecraft:elytra"
        ],
        // Any item IDs to blacklist even if their tags match. IE: "minecraft:diamond_leggings" will never be swapped to if enabled in this list.
        blacklist: []
    },
    // ####################################
    // # Tool configuration for HotSwap #
    // ####################################
    tools:     {
        // Enable replacing a broken tool with the next best candidate.
        enabled: true,
        // Which tag groups to consider when swapping tools.
        // Order does not matter.
        tags: [
            "#minecraft:axes",
            "#minecraft:shovels",
            "#minecraft:pickaxes",
            "#minecraft:swords",
            "#minecraft:hoes",
            "#minecraft:shields"
        ],
        // Any item IDs to blacklist even if their tags match. IE: "minecraft:diamond_shovel" will never be swapped to if enabled in this list.
        blacklist: []
    },
    // ###################################
    // # Debug configuration for HotSwap #
    // ###################################
    debug:     {
        // Enable or disable debug logging.
        debug_logging: false,
        // Enable or disable logging of HotSwap's actions.
        // Possible values: "OFF" | "ERROR" | "WARN" | "INFO" | "DEBUG"
        log_level: "INFO",
        // Show the alpha message when the mod is loaded if the version is alpha.
        ignore_alpha_message: false
    }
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
