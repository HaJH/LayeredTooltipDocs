> Fully customize tooltip appearance and interaction behavior.
> You can create custom tooltip appearance and behavior by implementing the `ILayeredTooltipWidget` interface.

#### Implementing the Interface

**Blueprint Implementation:**

1. Create a widget Blueprint and set its parent class to `LayeredTooltipUserWidget`, which already implements the `ILayeredTooltipWidget` interface.
2. Implement each interface function in Blueprint.

:::warning
Do not add the interface to a regular widget Blueprint through `Class Settings → Interfaces`. The tooltip system needs the native implementation in `LayeredTooltipUserWidget`, and a widget without it fails to open as a tooltip.
:::

![Custom Tooltip Widget-20250802145119869.webp](/assets/Custom%20Tooltip%20Widget/Custom%20Tooltip%20Widget-20250802145119869.webp)

**C++ Implementation:**

```cpp
UCLASS()
class UMyCustomTooltipWidget : public ULayeredTooltipUserWidget
{
    GENERATED_BODY()
public:
    // Content
    virtual void InitializeLayeredTooltip_Implementation(const FLayeredToolTipTriggerData& TriggerData) override;
    virtual void SetLayeredTooltipTitle_Implementation(const FText& InText) override;
    virtual void SetLayeredTooltipText_Implementation(const FText& InText) override;
    
    // Optional implementation
    virtual void OnLayeredTooltipPinned_Implementation(bool bPinned) override;
    virtual void OnLayeredTooltipStartTimer_Implementation(float Time) override;
    virtual void OnLayeredTooltipStopTimer_Implementation() override;

protected:
    virtual void NativeDestruct() override;
};
```

`ULayeredTooltipUserWidget` notifies the tooltip system when the widget is destroyed. If you implement `ILayeredTooltipWidget` on another class, you must broadcast `GetOnTooltipDestroyDelegate()` yourself.

#### Advanced Initialization

**Payload-Based Dynamic Configuration:**

```cpp
void UMyCustomTooltipWidget::InitializeLayeredTooltip_Implementation(const FLayeredToolTipTriggerData& TriggerData)
{
    // Change layout based on metadata
    FString Type = TriggerData.TooltipData.FindRef("Type");
    ConfigureLayoutForType(Type);
    
    // Process complex data through payload
    if (TriggerData.TriggerPayload)
    {
        ProcessPayloadData(TriggerData.TriggerPayload);
    }
}

void UMyCustomTooltipWidget::ProcessPayloadData(UObject* Payload)
{
    if (UItemData* Item = Cast<UItemData>(Payload))
    {
        // Display real-time item information
        UpdateItemStats(Item);
        BuildDynamicContent(Item);
    }
    else if (ACharacter* Character = Cast<ACharacter>(Payload))
    {
        // Monitor character status in real-time
        MonitorCharacterStats(Character);
    }
}
```

#### Pin State Management

**Interactive Element Control:**

```cpp
void UMyCustomTooltipWidget::OnLayeredTooltipPinned_Implementation(bool bPinned)
{
    if (bPinned)
    {
        // Advanced features shown only when pinned
        DetailedInfoPanel->SetVisibility(ESlateVisibility::Visible);
        InteractiveButtons->SetVisibility(ESlateVisibility::Visible);
        
        // Start real-time updates
        StartRealtimeUpdates();
    }
}

void UMyCustomTooltipWidget::NativeDestruct()
{
    StopRealtimeUpdates();
    Super::NativeDestruct();
}
```

`OnLayeredTooltipPinned` is called with `true` when the tooltip is pinned. It is not called again when the tooltip closes, so clean up in `NativeDestruct`.

**Custom Timer UI:**

```cpp
void UMyCustomTooltipWidget::OnLayeredTooltipStartTimer_Implementation(float Time)
{
    // Custom timer animation
    if (TimerWidget)
    {
        TimerWidget->StartCountdown(Time);
    }
    
    // Visual feedback
    PlayTimerStartEffect();
}
```

#### Nested Tooltip Support

**Dynamic Rich Text Configuration:**

```cpp
void UMyCustomTooltipWidget::NativeConstruct()
{
    Super::NativeConstruct();
    
    // Add decorators to all rich text blocks
    TArray<UWidget*> AllWidgets;
    WidgetTree->GetAllWidgets(AllWidgets);
    
    for (UWidget* Widget : AllWidgets)
    {
        if (URichTextBlock* RichText = Cast<URichTextBlock>(Widget))
        {
            RichText->SetDecorators({ULayeredTooltipDecorator::StaticClass()});
        }
    }
}
```

#### Register in Plugin Settings

![Dynamically Configuring Tooltip Widgets Using Metadata_1.webp](/assets/Dynamically%20Configuring%20Tooltip%20Widgets%20Using%20Metadata/Dynamically%20Configuring%20Tooltip%20Widgets%20Using%20Metadata_1.webp) 

Set your custom widget class in `Project Settings → Plugins → LayeredTooltip Settings → Layered Tooltip Widget Class`.