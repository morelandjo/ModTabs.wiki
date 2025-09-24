# Custom Tabs Documentation

This feature allows you to create custom tabs via JSON configuration files that can:
- Display any item as the tab icon
- Execute various actions when clicked
- Be conditionally loaded based on mod requirements

This is intended as a resource for modpack developers who want to have a custom tab for certain gui systems. For example, there are many different mods that provide books to explain the mod, and some packs will give the player 5 books when they spawn in. Instead, you could add 5 tabs to activate those books, which would free up inventory space and possibly reduce the feeling of overcomplexity.

# This feature is highly experimental
- When in doubt, contact me or submit an issue. Every mod is made slightly differently, and there are many different gui systems and interactions. I may need to custom code a solution to the screen you want to open.
- Expect bugs and expect things to break

## Getting Started

1. **Enable Custom Tabs**: In your mod configuration, ensure "Enable Custom Tabs" is set to `true`
2. **Create Configuration Directory**: The game will automatically create `config/modtabs/custom_tabs/` when you first run with the feature enabled
3. **Add JSON Files**: Place your custom tab JSON files in the `config/modtabs/custom_tabs/` directory
4. **Restart Game**: Custom tabs are loaded on game startup

## JSON Schema

### Basic Structure
```json
{
  "tabId": "unique_identifier",
  "enabled": true,
  "icon": {
    "item": "mod:item_id",
    "fallbackItem": "minecraft:book",
    "scale": 1.0
  },
  "tooltip": "Tab Tooltip Text",
  "order": 100,
  "action": {
    "type": "action_type",
    // action-specific parameters
  },
  "requiredMods": ["mod1", "mod2"]
}
```

### Required Fields
- `tabId`: Unique identifier for your tab
- `icon.item`: Item ID to use as the tab icon
- `action.type`: Type of action to perform when clicked

### Optional Fields
- `enabled`: Whether the tab is active (default: `true`)
- `icon.fallbackItem`: Item to use if main item doesn't exist (default: `"minecraft:book"`)
- `icon.scale`: Scale factor for the icon (default: `1.0`)
- `tooltip`: Custom tooltip text (default: auto-generated)
- `order`: Display order priority (default: `100`)
- `requiredMods`: Array of mod IDs that must be loaded (default: `[]`)

## Action Types

### 1. Use Item (`use_item`)
Simulates right-clicking an item. Best for items that open GUIs when used.

```json
{
  "action": {
    "type": "use_item",
    "item": "examplemod:guidebook"
  }
}
```

**Limitations**:
- May not work with all modded items. If it doesn't work open a github issue, let me know what you're trying to do and provide your json. 
- Some items require specific NBT data or player state
- Some items require being in the players hand, or other requirements to show a screen, but I am trying a few things to get around that. My intention is for instruction books to be opened without needing to be in the players hand. If something isn't working submit an issue.

### 2. Open Screen (`open_screen`)
Directly opens a screen by class name.

```json
{
  "action": {
    "type": "open_screen",
    "screenClass": "com.example.mod.client.gui.ExampleScreen"
  }
}
```

**Limitations**:
- Requires knowing the exact class name. Generally this means the mod needs source available, or you are the developer of the mod, or you're familiar enough with mod development that you can debug your way around to find the right class.
- Screen must have a compatible constructor (no arguments or Player argument)
- May not work with screens that require special initialization
- Again if something doesn't work let me know and I may be able to think of a workaround

### 3. Run Command (`run_command`)
Executes a client command.

```json
{
  "action": {
    "type": "run_command",
    "command": "time query daytime"
  }
}
```

**Notes**:
- Commands run as the client player
- Don't include the leading slash in the command
- May be helpful for certain mods that use commands to open their guis

### 4. Keybind (Future)
Simulate keybind presses (not yet implemented).

```json
{
  "action": {
    "type": "keybind",
    "keybind": "inventory"
  }
}
```

### 5. Patchouli Integration

  ModTabs includes comprehensive support for
  https://github.com/VazkiiMods/Patchouli guidebooks.

  Features

  - Native Patchouli API Integration: Uses Patchouli's official API for
  seamless book opening
  - Automatic Icon Detection: Displays the actual book item as the tab icon        
  - Intelligent Fallback System: Falls back to item simulation if Patchouli API    
   is unavailable

  Usage

  Create a JSON file in config/modtabs/custom_tabs/ with the following
  structure:
```
  {
    "tabId": "my_patchouli_book",
    "enabled": true,
    "icon": {
      "item": "mymod:guide_book",
      "fallbackItem": "minecraft:book",
      "patchouliBook": "mymod:guide_book",
      "scale": 1.0
    },
    "tooltip": "My Mod Guide",
    "order": 50,
    "action": {
      "type": "open_patchouli_book",
      "bookId": "mymod:guide_book"
    },
    "requiredMods": [
      "patchouli",
      "mymod"
    ]
  }
```
  Configuration Options

  - patchouliBook: (Optional) Specifies the Patchouli book ID for icon
  generation
  - bookId: The ResourceLocation ID of the Patchouli book (format:
  namespace:book_name)
  - fallbackItem: Item to display if the Patchouli book icon cannot be loaded      

  Examples

  Ars Nouveau Integration
```
  {
    "tabId": "ars_nouveau_worn_notebook",
    "enabled": true,
    "icon": {
      "item": "ars_nouveau:worn_notebook",
      "fallbackItem": "minecraft:book",
      "patchouliBook": "ars_nouveau:worn_notebook"
    },
    "tooltip": "Ars Nouveau - Worn Notebook",
    "order": 45,
    "action": {
      "type": "open_patchouli_book",
      "bookId": "ars_nouveau:worn_notebook"
    },
    "requiredMods": [
      "patchouli",
      "ars_nouveau"
    ]
  }
```

## Examples

### Mod Guidebook Tab
```json
{
  "tabId": "create_manual",
  "enabled": true,
  "icon": {
    "item": "create:wrench",
    "fallbackItem": "minecraft:book"
  },
  "tooltip": "Create Manual",
  "order": 90,
  "action": {
    "type": "use_item",
    "item": "create:wrench"
  },
  "requiredMods": ["create"]
}
```

### JEI Recipe Browser
```json
{
  "tabId": "jei_recipes",
  "enabled": true,
  "icon": {
    "item": "minecraft:crafting_table"
  },
  "tooltip": "Recipe Browser",
  "order": 85,
  "action": {
    "type": "run_command",
    "command": "jei"
  },
  "requiredMods": ["jei"]
}
```

## Troubleshooting

### Debug Logging
Enable "Custom Tabs Debug Logging" in the configuration for detailed information about:
- Tab loading process
- Action execution attempts
- Error details

## File Location
- **Config Directory**: `config/modtabs/custom_tabs/`
- **Example Files**: Copy from `config/modtabs/custom_tabs/example_tab.json`


## Limitations
- Custom tabs are loaded at game startup only
- Item use simulation may not work perfectly with all modded items for icons
- Some mod integrations may be complex or impossible to replicate without contacting me for an enhancement to Mod Tabs

## Support
If you encounter issues:
1. Check the game logs for error messages
2. Verify your JSON syntax using an online JSON validator
3. Test with the provided example files first
4. Report bugs on the issue tracker with your JSON configuration and log files