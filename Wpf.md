## Getting Started

To effectively use the Wpf libraries, you should directly reference the NuGet package [MaSch.Presentation.Wpf.Themes](https://www.nuget.org/packages/MaSch.Presentation.Wpf.Themes/) which already includes the packages for common Wpf functionalities and theming. You can also just reference the [MaSch.Presentation.Wpf.Controls](https://www.nuget.org/packages/MaSch.Presentation.Wpf.Controls/) package, if you want to use the controls provided by the library.

After the NuGet package has been installed you need to add the `ControlStyles.xaml` file from the `MaSch.Presentation.Wpf.Themes` project to you `app.xaml` as a merged dictionary, so that all themes and translations are loaded properly.

``` XAML
<Application x:Class="MyApp.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             Startup="App_OnStartup">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="/MaSch.Presentation.Wpf.Themes;component/ControlStyles.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```