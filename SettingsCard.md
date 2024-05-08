# Settings Card (Custom Control)

## Definition

- Namespace: [ShuttleUI.Controls](https://github.com/D-Naveenz/ShuttleUI/tree/master/ShuttleUI/Controls)
- Inheritance: [Object] &rarr; [DependencyObject] &rarr; [UIElement] &rarr; [FrameworkElement] &rarr; [Control] &rarr; [ContentControl] &rarr; [ButtonBase] &rarr; SeetingsCard

The `SettingsCard` is a control designed to display settings within your application. It adopts the default styling of Windows 11, ensuring ease of use and compliance with all accessibility standards, enhancing the appearance of your settings page. The Header, Description, HeaderIcon, and Content properties can be customized to facilitate a user-friendly experience.

C#:
```csharp
[TemplatePart(Name = ActionIconPresenterHolder, Type = typeof(Viewbox))]
[TemplatePart(Name = HeaderPresenter, Type = typeof(ContentPresenter))]
[TemplatePart(Name = DescriptionPresenter, Type = typeof(ContentPresenter))]
[TemplatePart(Name = HeaderIconPresenterHolder, Type = typeof(Viewbox))]
[TemplateVisualState(Name = NormalState, GroupName = CommonStates)]
[TemplateVisualState(Name = PointerOverState, GroupName = CommonStates)]
[TemplateVisualState(Name = PressedState, GroupName = CommonStates)]
[TemplateVisualState(Name = DisabledState, GroupName = CommonStates)]
[TemplateVisualState(Name = RightState, GroupName = ContentAlignmentStates)]
[TemplateVisualState(Name = RightWrappedState, GroupName = ContentAlignmentStates)]
[TemplateVisualState(Name = RightWrappedNoIconState, GroupName = ContentAlignmentStates)]
[TemplateVisualState(Name = LeftState, GroupName = ContentAlignmentStates)]
[TemplateVisualState(Name = VerticalState, GroupName = ContentAlignmentStates)]
[TemplateVisualState(Name = NoContentSpacingState, GroupName = ContentSpacingStates)]
[TemplateVisualState(Name = ContentSpacingState, GroupName = ContentSpacingStates)]
public class SettingsCard : ButtonBase
```

XAML:
```xml
<suic:SettingsCard>
    <!-- Content -->
</suic:SettingsCard>
```

## Examples

XAML:
```xml
<!--  Licensed to the .NET Foundation under one or more agreements. The .NET Foundation licenses this file to you under the MIT license. See the LICENSE file in the project root for more information.  -->
<Page x:Class="SettingsControlsExperiment.Samples.SettingsCardSample"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:suic="using:ShuttleUI.Controls"
      xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
      xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
      xmlns:ui="using:CommunityToolkit.WinUI"
      mc:Ignorable="d">
    <StackPanel Spacing="4">

        <suic:SettingsCard x:Name="settingsCard"
                               Description="This is a default card, with the Header, HeaderIcon, Description and Content set."
                               Header="This is the Header"
                               HeaderIcon="{ui:FontIcon Glyph=}"
                               IsEnabled="{x:Bind IsCardEnabled, Mode=OneWay}">
            <ComboBox SelectedIndex="0">
                <ComboBoxItem>Option 1</ComboBoxItem>
                <ComboBoxItem>Option 2</ComboBoxItem>
                <ComboBoxItem>Option 3</ComboBoxItem>
            </ComboBox>
        </suic:SettingsCard>

        <suic:SettingsCard Description="You can use a FontIcon, SymbolIcon or BitmapIcon to set the cards HeaderIcon."
                               Header="Icon options"
                               HeaderIcon="{ui:BitmapIcon Source=ms-appx:///Assets/AppTitleBar.scale-200.png}"
                               IsEnabled="{x:Bind IsCardEnabled, Mode=OneWay}">
            <ToggleSwitch />
        </suic:SettingsCard>

        <suic:SettingsCard Header="A card with custom objects as its Description"
                               IsEnabled="{x:Bind IsCardEnabled, Mode=OneWay}">
            <suic:SettingsCard.Description>
                <HyperlinkButton Content="Learn more about Phone Link" />
            </suic:SettingsCard.Description>
            <Button Content="Open Phone Link"
                    Style="{StaticResource AccentButtonStyle}" />
        </suic:SettingsCard>

        <suic:SettingsCard Description="When resizing a SettingsCard, the Content will wrap vertically. You can override this breakpoint by setting the SettingsCardWrapThreshold resource. For edge cases, you can also hide the icon by setting SettingsCardWrapNoIconThreshold."
                               Header="Adaptive layouts"
                               HeaderIcon="{ui:FontIcon Glyph=}"
                               IsEnabled="{x:Bind IsCardEnabled, Mode=OneWay}">
            <suic:SettingsCard.Resources>
                <x:Double x:Key="SettingsCardWrapThreshold">800</x:Double>
                <x:Double x:Key="SettingsCardWrapNoIconThreshold">600</x:Double>
            </suic:SettingsCard.Resources>
            <Button Content="This control will wrap vertically!"
                    Style="{StaticResource AccentButtonStyle}" />
        </suic:SettingsCard>

        <suic:SettingsCard Header="This is a card with a Header only" />
    </StackPanel>
</Page>
```

## Properties

| Property | Description | Type | Default Value |
|---|---|---|---|
| | | |

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[Object]: <https://learn.microsoft.com/en-us/dotnet/api/system.object>
[DependencyObject]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.dependencyobject?view=winrt-22621>
[UIElement]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.uielement?view=winrt-22621>
[FrameworkElement]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.frameworkelement?view=winrt-22621>
[Control]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.controls.control?view=winrt-22621>
[ContentControl]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.controls.contentcontrol?view=winrt-22621>
[DataTemplate]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.datatemplate?view=winrt-22621>
[DataTemplateSelector]: <https://learn.microsoft.com/en-us/windows/apps/design/controls/data-template-selector>
[Uri]: <https://learn.microsoft.com/en-us/dotnet/api/system.uri?view=net-8.0>
[string]: <https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/>
[StorageFile]: <https://learn.microsoft.com/en-us/uwp/api/windows.storage.storagefile?view=winrt-22621>
[ButtonBase]: <https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.controls.primitives.buttonbase?view=winrt-22621>

[MediaBackgroundType]: <#mediabackgroundtype>
[BackgroundTemplateSelector]: <#backgroundtemplateselector>