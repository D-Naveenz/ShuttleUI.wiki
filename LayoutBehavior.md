# LayoutBehavior (Behavior Class)

## Definition

Namespace: ShuttleUI.Behaviors

LayoutBehavior is a behavior class within the ShuttleUI library designed for WinUI 3 applications. It provides fine control over layout spacing, allowing developers to customize margins and padding for UI elements. By attaching the LayoutBehavior to a Frame, developers can easily adjust the spacing within their application's navigation or page content.

C#:
```csharp
public class LayoutBehavior : Behavior<Frame>
```

XAML: (Implementation in NavigationView)
```xml
<NavigationView>
    <!-- Implementation of the Menu Items and the NavigationViewHeaderBehavior -->
    <Grid x:Name="NavFrameContainer">
       <Frame x:Name="NavigationFrame">
          <i:Interaction.Behaviors>
              <suib:LayoutBehavior
                  DefaultThicknessType="Margin" 
                  DefaultThickness="{StaticResource NavigationViewPageContentMargin}" />
          </i:Interaction.Behaviors>
       </Frame>
    </Grid>
</NavigationView>
```

## Examples
The following example shows how to customize the layout spacing within the Page,

```xml
<Page
    xmlns:suib="using:ShuttleUI.Behaviors"
    suib:LayoutBehavior.Thickness="20,10,20,0">
</Page>
```

The default **ThicknessType** is the margin of the **NavigationFrame**. However, LayoutBehavior also allows you to change it to padding. The padding will be applied to the attached control. The NavigationFrame will be free from layout spacing properties.

```xml
<Page
    xmlns:suib="using:ShuttleUI.Behaviors"
    suib:LayoutBehavior.Thickness="20,10,20,0"
    suib:LayoutBehavior.ThicknessType="Padding">
</Page>
```

You can also apply this padding to any control within the page.

```xml
<Page
    xmlns:suic="using:ShuttleUI.Controls"
    xmlns:suib="using:ShuttleUI.Behaviors"
    suib:LayoutBehavior.Thickness="{StaticResource NavigationViewPageContentMargin}">

    <Grid x:Name="ContentArea">
        <suic:MediaBackgroundPanel x:Name="MediaBackgroundPanel" 
                                   Source="/Assets/images/background.jpeg" 
                                   suib:LayoutBehavior.ThicknessType="Padding">
            <StackPanel>
                <!-- Content goes here -->
            </StackPanel>
        </suic:MediaBackgroundPanel>
    </Grid>
</Page>
```

ThicknessType can be set to **None** to disable spacing.

```xml
<Page
    xmlns:suib="using:ShuttleUI.Behaviors"
    suib:LayoutBehavior.ThicknessType="None">
</Page>
```

## Remarks
LayoutBehavior allows fine control over layout spacing within WinUI 3 applications, enabling customization of margins and padding for different UI elements.

## Properties
- **DefaultThickness**: Gets or sets the default thickness for spacing.
- **DefaultThicknessType**: Gets or sets the default thickness type (Margin or Padding).
- **Thickness**: Attached property to set the thickness for a specific UI element. Type: Thickness
- **ThicknessType**: Attached property to set the thickness type (Margin or Padding) for a specific UI element. Type: FrameThicknessType