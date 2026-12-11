---
sidebar_position: 4
---
#### Force Controlling Tooltips

> Functions for immediately displaying or hiding tooltips, or directly controlling the tooltip system.

##### Force Tooltip Display

1. **Force Display and Pin Tooltips**
    
    ```cpp
    // Close all tooltips and force display the specified object's tooltip with pinning
    ULayeredTooltipFunctionLibrary::ForceShowAndPinTooltip(MyObject);
    ```
    
2. **Pin Tooltip**
    
    ```cpp
    // Pin the currently displayed tooltip (remains visible when mouse moves away)
    ULayeredTooltipFunctionLibrary::PinTooltip(MyObject);
    ```
    

##### Closing Tooltips

1. **Close All Tooltips**
    
    ```cpp
    // Close all tooltips (including pinned tooltips)
    ULayeredTooltipFunctionLibrary::CloseAllTooltips();
    ```
    

##### System Control

1. **Enable/Disable Tooltip System**
    
    ```cpp
    // Disable tooltip system (all tooltips close automatically)
    ULayeredTooltipFunctionLibrary::SetLayeredTooltipsEnable(false);
    
    // Re-enable
    ULayeredTooltipFunctionLibrary::SetLayeredTooltipsEnable(true);
    
    // Check activation status
    bool bEnabled = ULayeredTooltipFunctionLibrary::AreLayeredTooltipsEnabled();
    ```
    
2. **Enable/Disable Automatic Pinning** (C++ only, 1.2+)

    ```cpp
    #include "LayeredTooltipSubsystem.h"

    // Stop tooltips from pinning on hover while an item is being dragged
    void UInventoryWidget::SetDragging(bool bDragging)
    {
        if (ULayeredTooltipSubsystem* Tooltips = ULayeredTooltipSubsystem::Get(this))
        {
            Tooltips->SetAutoPinEnabled(!bDragging);
        }
    }
    ```

    Tooltips still appear on hover, and `PinTooltip` and `ForceShowAndPinTooltip` still work. Remember to turn it back on, because the value is kept across level changes.

    To keep a single tooltip from ever being pinned, set `bCanBePinned` to `false` in its trigger data instead. This also works in Blueprints.

3. **Status Queries**
    
    ```cpp
    // Check if any tooltips are currently displayed
    bool bAnyVisible = ULayeredTooltipFunctionLibrary::IsAnyLayeredTooltipVisible();
    
    // Check if mouse is over any tooltip
    bool bMouseOverTooltip = ULayeredTooltipFunctionLibrary::IsMouseOverAnyTooltip();
    ```
    

##### Use Cases

- **Tutorials**: Force display tooltips at specific steps
- **Game Pause**: Close all tooltips when game is paused
- **Modal UI**: Disable tooltip system when important UI opens
- **Debugging**: Test tooltip behavior during development

##### Related Functions

```cpp
// Force tooltip display
static void ForceShowAndPinTooltip(UObject* InTriggerObject);
static void PinTooltip(UObject* TriggerObject);

// Close tooltips
static void CloseAllTooltips();

// System control
static void SetLayeredTooltipsEnable(bool bEnabled);
static bool AreLayeredTooltipsEnabled();

// Automatic pinning (ULayeredTooltipSubsystem, C++ only, 1.2+)
void SetAutoPinEnabled(bool bEnabled);
bool IsAutoPinEnabled() const;

// Status queries
static bool IsAnyLayeredTooltipVisible();
static bool IsMouseOverAnyTooltip();
```