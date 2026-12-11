---
sidebar_position: 1
---
> `ULayeredTooltipFunctionLibrary` is a Blueprint function library that provides access to most tooltip system features. A few features are available only in C++ through [`ULayeredTooltipSubsystem`](#c-subsystem).

#### Registration & Management

**RegisterWidgetAsTooltipTrigger**

```cpp
static void RegisterWidgetAsTooltipTrigger(UWidget* InWidget, const FLayeredToolTipTriggerData& TooltipTriggerData, bool bTransient = false);
```

- **Description:** Registers a widget as a tooltip trigger
- **Parameters:**
    - `InWidget`: Widget to register (must be added to layout)
    - `TooltipTriggerData`: Tooltip data and settings
    - `bTransient`: If true, creates a transient trigger (automatically removed when tooltip hierarchy changes)

`FLayeredToolTipTriggerData` has the following members:

| Member | Default | Description |
| --- | --- | --- |
| `TooltipText` | Empty | Text to display. The default text provider uses this first when it is set. |
| `TooltipData` | Empty | Key-value metadata passed to the text provider and tooltip widget |
| `bCanBePinned` | `true` | If false, this trigger's tooltip cannot be pinned |
| `TriggerPayload` | `nullptr` | Object passed to the text provider and tooltip widget |

**UnregisterTooltipTriggerByWidget**

```cpp
static void UnregisterTooltipTriggerByWidget(UWidget* InWidget);
```

- **Description:** Unregisters tooltip from widget
- **Purpose:** Prevents memory leaks when widget is destroyed

**RegisterObjectAsTooltipTrigger**

```cpp
static void RegisterObjectAsTooltipTrigger(UObject* InTriggerObject, const FLayeredToolTipTriggerData& TooltipTriggerData, bool bTransient = false);
```

- **Description:** Registers any UObject as a tooltip trigger
- **Purpose:** Adds tooltips to non-widget objects like actors and components
- **Requirements:** Must implement `ILayeredTooltipObject` interface (C++ only)

**UnregisterTooltipTriggerByObject**

```cpp
static void UnregisterTooltipTriggerByObject(UObject* InTriggerObject);
```

- **Description:** Unregisters tooltip from object

**IsRegisteredAsTooltipTrigger**

```cpp
static bool IsRegisteredAsTooltipTrigger(UObject* InObject);
```

- **Description:** Checks if object is registered as tooltip trigger
- **Return Value:** Registration status (true/false)

#### System Control

**SetLayeredTooltipsEnable**

```cpp
static void SetLayeredTooltipsEnable(bool bEnabled);
```

- **Description:** Enables/disables entire tooltip system
- **Purpose:** Hide all tooltips during cutscenes or special game modes

**AreLayeredTooltipsEnabled**

```cpp
static bool AreLayeredTooltipsEnabled();
```

- **Description:** Check tooltip system activation status

**CloseAllTooltips**

```cpp
static void CloseAllTooltips();
```

- **Description:** Close all currently displayed tooltips
- **Purpose:** Clean up tooltips when opening menus or dialogs

#### Configuration

**SetTooltipTriggerDisplayDelay**

```cpp
static void SetTooltipTriggerDisplayDelay(UObject* InTriggerObject, float Delay);
```

- **Description:** Set display delay time for specific trigger
- **Parameters:**
    - `Delay`: Delay time in seconds (0.0 for instant display)

**SetTooltipTriggerOffset**

```cpp
static void SetTooltipTriggerOffset(UObject* InTriggerObject, const FVector2D& InOffset);
```

- **Description:** Set position offset for specific trigger
- **Parameters:**
    - `InOffset`: Distance from the anchor in pixels (x: horizontal distance, y: distance above). Overrides **Tooltip Position Offset** in the plugin settings.

#### Query Functions

**GetLayeredTooltipWidget**

```cpp
static UUserWidget* GetLayeredTooltipWidget(const UObject* TriggerObject);
```

- **Description:** Returns tooltip widget associated with trigger object
- **Return Value:** Active tooltip widget or nullptr
- **Purpose:** Dynamic tooltip content modification, custom interactions

**IsAnyLayeredTooltipVisible**

```cpp
static bool IsAnyLayeredTooltipVisible();
```

- **Description:** Check if any tooltips are currently displayed
- **Purpose:** UI state management, game logic condition checking

**IsTooltipPinned**

```cpp
static bool IsTooltipPinned(const UObject* TriggerObject);
```

- **Description:** Check if specific trigger's tooltip is pinned

#### Display Control

**ForceShowAndPinTooltip**

```cpp
static void ForceShowAndPinTooltip(UObject* InTriggerObject);
```

- **Description:** Immediately display and pin tooltip
- **Purpose:** Tutorials, forcing display of important information
- **Behavior:** Close all existing tooltips → Display specified tooltip → Immediately pin

**PinTooltip**

```cpp
static void PinTooltip(UObject* TriggerObject);
```

- **Description:** Pin currently displayed tooltip
- **Effect:** Tooltip remains visible when mouse moves away, enables interactive elements

#### Priority System

**SetPriorityTrigger**

```cpp
static void SetPriorityTrigger(UObject* InTriggerObject);
```

- **Description:** Set specified trigger as priority trigger
- **Effect:** Always displays tooltip regardless of mouse hover
- **Purpose:** NPC interactions, quest guidance

**SetPriorityTriggerById**

```cpp
static void SetPriorityTriggerById(const FString& InTriggerId);
```

- **Description:** Set priority trigger by ID
- **Requirements:** Trigger must be registered first

**ClearPriorityTrigger**

```cpp
static void ClearPriorityTrigger();
```

- **Description:** Clear priority trigger
- **Effect:** Restore normal mouse hover behavior

#### Mouse Interaction

**IsMouseOverAnyTooltip**

```cpp
static bool IsMouseOverAnyTooltip();
```

- **Description:** Check if mouse is over any tooltip
- **Purpose:** Prevent tooltip closure when interacting with tooltip content

#### Positioning Utilities

**CalculateTooltipPositionAtCursor**

```cpp
static FVector2D CalculateTooltipPositionAtCursor(UWidget* Widget, FVector2D InOffset);
```

- **Description:** Calculate optimal tooltip position based on mouse cursor
- **Return Value:** Tooltip position considering screen boundaries (viewport coordinates)
- **Note:** The positioning functions place the widget on the right whenever it fits. They do not remember which side it was on before.

**CalculateClampedTooltipPosition**

```cpp
static FVector2D CalculateClampedTooltipPosition(UWidget* Widget, FVector2D InOffset, FVector2D DesiredPosition);
```

- **Description:** Calculate tooltip position with screen boundary constraints
- **Parameters:**
    - `DesiredPosition`: Desired position (viewport coordinates)
- **Return Value:** Position adjusted within screen boundaries

**PositionTooltipWidgetAtCursor**

```cpp
static void PositionTooltipWidgetAtCursor(UUserWidget* UserWidget, FVector2D InOffset);
```

- **Description:** Position tooltip widget near mouse cursor
- **Behavior:** Calculate widget size → Calculate optimal position → Place in viewport

**PositionTooltipWidgetAtPosition**

```cpp
static void PositionTooltipWidgetAtPosition(UUserWidget* UserWidget, FVector2D InOffset, FVector2D DesiredPosition);
```

- **Description:** Position tooltip widget at specified screen coordinates
- **Purpose:** Actor-based tooltips, custom positioning

#### Settings Access

**GetLayeredTooltipSettings**

```cpp
static ULayeredTooltipSettings* GetLayeredTooltipSettings();
```

- **Description:** Return plugin settings instance
- **Purpose:** Read settings at runtime, dynamic configuration changes

#### C++ Subsystem

`ULayeredTooltipSubsystem` is the game instance subsystem that runs the tooltip system. Use `ULayeredTooltipFunctionLibrary` for most work, and the subsystem for the features below. These functions are not exposed to Blueprints.

```cpp
#include "LayeredTooltipSubsystem.h"

// Returns nullptr if there is no game instance
ULayeredTooltipSubsystem* Tooltips = ULayeredTooltipSubsystem::Get(this);
```

:::note
`FLayeredTooltipManager` is deprecated since 1.1. See [Upgrading from 1.0](../Release%20Notes.md#upgrading-from-10).
:::

**SetAutoPinEnabled** (1.2+)

```cpp
void SetAutoPinEnabled(bool bEnabled);
```

- **Description:** Turns automatic pinning on hover on or off. Enabled by default.
- **Purpose:** Prevent tooltips from pinning while the player is doing something else, such as dragging an item
- **Behavior:**
    - Turning it off cancels a pin countdown in progress
    - Tooltips still appear on hover, and tooltips that are already pinned stay pinned
    - `PinTooltip` and `ForceShowAndPinTooltip` still work
    - The value is kept until you change it or the game instance ends

**IsAutoPinEnabled** (1.2+)

```cpp
bool IsAutoPinEnabled() const;
```

- **Description:** Check if automatic pinning on hover is enabled