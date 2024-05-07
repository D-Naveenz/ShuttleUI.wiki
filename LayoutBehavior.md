# LayoutBehavior (Behavior Class)

## Definition

- Namespace: [ShuttleUI.Behaviors](https://github.com/D-Naveenz/ShuttleUI/tree/master/ShuttleUI/Behaviors)
- Inheritance: [Microsoft.Xaml.Interactivity.Behavior](https://github.com/Microsoft/XamlBehaviors/wiki)

`LayoutBehavior` provides fine control over layout spacing, allowing developers to customize margins and padding for UI elements. By attaching the LayoutBehavior to a [Frame](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.frame?view=windows-app-sdk-1.5), developers can easily adjust the spacing within their application's navigation or page content.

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
              <suib:LayoutBehavior DefaultThickness="{StaticResource NavigationViewPageContentMargin}" />
          </i:Interaction.Behaviors>
       </Frame>
    </Grid>
</NavigationView>
```

## Examples
The following example shows how to customize the layout spacing within the [Page](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.page?view=windows-app-sdk-1.5),

```xml
<Page
    xmlns:suib="using:ShuttleUI.Behaviors"
    suib:LayoutBehavior.Thickness="20,10,20,0">
</Page>
```

The default **ThicknessType** is the margin of the `NavigationFrame`. However, LayoutBehavior also allows you to change it to padding. The padding will be applied to the attached control. The `NavigationFrame` will be free from layout spacing properties.

```xml
<Page
    xmlns:suib="using:ShuttleUI.Behaviors"
    suib:LayoutBehavior.Thickness="20,10,20,0"
    suib:LayoutBehavior.ThicknessType="Padding">
</Page>
```

## Remarks
- **DefaultThickness** and **DefaultThicknessType** properties provide default spacing values for the behavior attached to the frame. The default ThicknessType is set to Margin.
- **ThicknessType** can be `Margin`, `Padding`, or `None`.
- Usually, **Thickness** and **ThicknessType** properties are attached to the [Page](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.page?view=windows-app-sdk-1.5), but you can attach them to different controls. The following example shows how to set the spacing as a padding of the `MediaBackgroundPanel`.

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

### ThicknessType
`ThicknessType` is an [enum](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) that is used to determine the spacing type of the selected UI control.

## Properties

| Property | Description | Type | Default Value |
|---|---|---|---|
| **DefaultThickness** | Gets or sets the default thickness for spacing | [Thickness][Thickness-link] | 0 |
| **DefaultThicknessType** | Gets or sets the default thickness type | [ThicknessType][ThicknessType-link] | `Margin` |
| **Thickness** | Attached property to set the thickness for a specific UI element | [Thickness][Thickness-link] | 0 |
| **ThicknessType** | Attached property to set the thickness type for a specific UI element | [ThicknessType][ThicknessType-link] | `Margin` |

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[Thickness-link]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.thickness?view=winrt-22621>
[ThicknessType-link]: <### ThicknessType>