---
sidebar_position: 7
---
### Debug Features

> You can analyze the tooltip system and resolve issues using the plugin's debug mode.

#### Enabling Debug Mode

**Enable in Plugin Settings:**

Check `Project Settings → Plugins → LayeredTooltip Settings → Layered Tooltip Debug`.

![5.Debug Features-20250802152905531.webp](/assets/Debug%20Features/5.Debug%20Features-20250802152905531.webp)

#### Debug Features

**Visual Debugging:**

- Highlight registered tooltip trigger areas
- Display the number of triggers and the names of registered objects on screen

Visual debugging is available only in the editor.

![5.Debug Features-20250802153011109.webp](/assets/Debug%20Features/5.Debug%20Features-20250802153011109.webp)

**Log Output:**

Trigger registration and pinning are logged at the `Verbose` level, whether or not debug mode is on. To see them, enter the following in the console:

```
Log LogLayeredTooltip Verbose
```

#### Checking Debug Information

**On-Screen Debug Information:** 

![5.Debug Features-20250802153218307.webp](/assets/Debug%20Features/5.Debug%20Features-20250802153218307.webp)

```
(Layered Tooltip Trigger - Widget Count : 5, Object Count: 3)
NPCInteraction_Guard
QuestGiver_Merchant
TreasureChest
```

Only registered objects are listed by name. Widgets are highlighted on screen instead.

**Metadata Output:** When debug mode is on and the default text provider has no string table, the tooltip shows its raw metadata:

```
----Raw Metadata----
Type: Item
ItemId: sword_001
Rarity: epic
Category: weapon
```

#### Console Commands

**Runtime Debug Control:**

```cpp
// Enable/disable at runtime in C++
ULayeredTooltipSettings* Settings = ULayeredTooltipSettings::Get();
Settings->bLayeredTooltipDebug = true;
```

**Stat Display:**

1. Enter `Stat LayeredTooltip` in console window 
   
   ![5.Debug Features-20250802153329922.webp](/assets/Debug%20Features/5.Debug%20Features-20250802153329922.webp)
   
2. Check performance metrics 
   
   ![5.Debug Features-20250802153434841.webp](/assets/Debug%20Features/5.Debug%20Features-20250802153434841.webp)

#### Troubleshooting

**Common Debugging Scenarios:**

1. **When tooltips are not displayed**
    - Check trigger areas in debug mode
    - Verify registration status in logs
2. **When metadata is not properly transmitted**
    - Check raw metadata with debug text
    - Verify key names for typos or omissions
3. **Performance issue analysis**
    - Check number of registered triggers
    - Analyze frequent registration/unregistration patterns

#### Important Notes

- Debug mode may impact performance; use only during development
- Disable debug mode in packaged builds
- The debug setting takes effect immediately, without restarting