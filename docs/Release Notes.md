---
sidebar_position: 9
---
> What changed in each version of the plugin. For the plugin version available for your engine, see [Supported Versions](./Getting%20Started/Installation.md#supported-versions).

#### 1.3

*December 11, 2026*

- **Fixed:** A crash when hovering a trigger whose tooltip text contains nested tooltips.
- **Fixed:** Crashes when triggers are registered while a tooltip is being pinned or closed.
- **Fixed:** Trigger payloads turning into invalid pointers after garbage collection. They now become null. See [Safe Usage](./Best%20Practices/Using%20Payloads%20in%20Tooltip%20Data.md#safe-usage).
- **Fixed:** Tooltip widgets that implement `ILayeredTooltipWidget` only in Blueprint not being shown.
- **Fixed:** The pin countdown staying on screen when automatic pinning is turned off with [`SetAutoPinEnabled`](./API%20References/Core%20Functions.md#c-subsystem).
- **Improved:** [`OnLayeredTooltipPinned`](./API%20References/Interfaces/ILayeredTooltipWidget%20API%20Reference.md#onlayeredtooltippinned) is now called with `false` just before a pinned tooltip closes.
- **Improved:** [Debug mode](./Debug%20Features.md) now logs tooltip registration, display, pinning, and closing.

#### 1.2

*December 10, 2026*

- **Improved:** Cursor-following tooltips [stay on the same side](./API%20References/Plugin%20Settings.md) while they fit.
- **New:** Added [`SetAutoPinEnabled`](./API%20References/Core%20Functions.md#c-subsystem) to toggle hover-to-pin in C++.
- **Fixed:** A crash when triggers changed during tooltip creation or replacement.

#### 1.1

*June 27, 2026*

- **New:** Optional auto-close for pinned tooltips when the cursor leaves the tooltip area. Off by default. See **Close Pinned On Cursor Leave** and **Pin Area Close Margin** in [Plugin Settings](./API%20References/Plugin%20Settings.md).
- **Improved:** Moved the tooltip manager into a game instance subsystem, `ULayeredTooltipSubsystem`, for cleaner lifetime management. `FLayeredTooltipManager` is deprecated.
- **Fixed:** Tooltip collider not being removed immediately after closing a pinned tooltip.

#### 1.0

*August 4, 2025*

- Initial release.

#### Upgrading from 1.0

Blueprints and C++ code that use `ULayeredTooltipFunctionLibrary` need no changes.

C++ code that calls `FLayeredTooltipManager` directly still works but produces deprecation warnings. Replace it with `ULayeredTooltipSubsystem`:

```cpp
// Before (1.0)
#include "LayeredTooltipManager.h"

FLayeredTooltipManager::Get().CloseTooltipFromLevel(1);
```

```cpp
// After (1.1+)
#include "LayeredTooltipSubsystem.h"

if (ULayeredTooltipSubsystem* Tooltips = ULayeredTooltipSubsystem::Get(this))
{
    Tooltips->CloseTooltipFromLevel(1);
}
```

`ULayeredTooltipSubsystem::Get` takes any object that belongs to a world, such as an actor, component, or widget, and returns `nullptr` if there is no game instance.
