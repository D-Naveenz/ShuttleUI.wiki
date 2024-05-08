# MediaBackgroundPanel (Custom Control)

## Definition

- Namespace: [ShuttleUI.Controls](https://github.com/D-Naveenz/ShuttleUI/tree/master/ShuttleUI/Controls)
- Inheritance: [Object] &rarr; [DependencyObject] &rarr; [UIElement] &rarr; [FrameworkElement] &rarr; [Control] &rarr; [ContentControl] &rarr; MediaBackgroundPanel

The `MediaBackgroundPanel` is a custom control designed to function similarly to a Grid, allowing developers to add dynamic backgrounds behind its content. It automatically detects whether the media source provided is an image or a video and loads it at runtime.

C#:
```csharp
[TemplatePart(Name = BackgroundHolder, Type = typeof(ContentPresenter))]
[TemplatePart(Name = ImagePresenter, Type = typeof(Image))]
[TemplatePart(Name = VideoPresenter, Type = typeof(MediaPlayerElement))]
public partial class MediaBackgroundPanel : ContentControl
```

XAML:
```xml
<suic:MediaBackgroundPanel>
    <!-- Content -->
</suic:MediaBackgroundPanel>
```

## Remarks
- The default template for the MediaBackgroundPanel includes data templates for the **ImageTemplate** and **MediaPlayerTemplate** properties. If customization is desired, different data templates can be applied to these properties.
- Typically, setting the **Source** property is the only consideration needed. As an inherently asynchronous action, setting the **Source** property does not have an awaitable syntax; however, interaction with the asynchronous aspects of source file loading is not required for most scenarios. The framework will automatically wait for the source file to return and will rerun the layout once the source file is available.

### Setting Source in XAML
You can set the Source property as an attribute in XAML. In this case, you're setting the Source attribute value as a Uniform Resource Identifier (URI) string that describes the location of the source file. This behavior relies on underlying type conversion that processes the string as a Uniform Resource Identifier (URI), and calls the equivalent of the *Uri(path)* constructor. Setting the Source property using a Uniform Resource Identifier (URI) string is a shortcut enabled by XAML. Note that the Uniform Resource Identifier (URI) here appears to be a absolute Uniform Resource Identifier (URI).

XAML:
```xml
<suic:MediaBackgroundPanel x:Name="MediaBackgroundPanel" Source="/Assets/images/background.jpeg">
    <!-- Content -->
</suic:MediaBackgroundPanel>
```

### Data Types

#### MediaBackgroundType
MediaBackgroundType is an [enum](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) that is used to determine the source type.
Values: `Image` | `Video` | `Unknown`

#### BackgroundTemplateSelector
BackgroundTemplateSelector is a [DataTemplateSelector] used to switch the [DataTemplate] of the background between **ImageTemplate** and **MediaPlayerTemplate** when the source changes.

## Properties

| Property | Description | Type | Default Value |
|---|---|---|---|
| **Source** | Gets or sets the source of the background content. It automatically detects whether the provided source is an image or a video. | [Uri] \| [string] | null |
| **BackgroundType** | Gets or sets the type of background content, which can be either an image or a video | [MediaBackgroundType] | `Unknown` |
| **BackgroundContent** | Gets or sets the element of the background described in MediaBackgroundType | [Uri] | null |
| **ImageTemplate** | Gets or sets the DataTemplate for the image background. | [DataTemplate] | null |
| **MediaPlayerTemplate** | Gets or sets the DataTemplate for the video background. | [DataTemplate] | null |
| **BackgroundSelector** | Gets or sets the DataTemplateSelector for selecting the appropriate background template. | [BackgroundTemplateSelector] | null |
| **SourceFile** | Gets the StorageFile of the source if the source is recognized as the current background. | [StorageFile] | null |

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

[MediaBackgroundType]: <#mediabackgroundtype>
[BackgroundTemplateSelector]: <#backgroundtemplateselector>