## Getting Started

To be able to use the source generators provided by the libraries, you need to add a reference to the NuGet package [MaSch.Generators](https://www.nuget.org/packages/MaSch.Generators/). The reference will take care of everything else, you can now have a look at all the available generators and how to setup each of them up.

## Generators

- [ObservableObjectGenerator](#ObservableObjectGenerator)
- [ObservablePropertiesGenerator](#ObservablePropertiesGenerator)
- [ShimsGenerator](#ShimsGenerator)
- [SqlQueryAccessorGenerator](#SqlQueryAccessorGenerator)
- [WpfIconFontGenerator](#WpfIconFontGenerator)
- [WrapperClassGenerator](#WrapperClassGenerator)

### ObservableObjectGenerator <a id="ObservableObjectGenerator"></a>

The `ObservableObjectGenerator` is used to generate all necessary code for a specified class to implement the `IObservableObject` interface from the [MaSch.Core](https://www.nuget.org/packages/MaSch.Core/) library, which also includes the `INotifyPropertyChanged` interface. Also the generator can be configured to just implement the `INotifyPropertyChanged` interface without the functionality that comes with the `IObservableObject` property (e.g. the `ObservablePropertiesGenerator` generator).

This generator is useful if you have a class that already derives from a base class, so you cannot derive from `MaSch.Core.Observable.ObservableObject`. For example: You want to provide some properties in a Wpf Window class without creating dependency properties.

To use this generator you just need to add one of the following code attributes to the class that should implement the needed interface:
- `MaSch.Core.Attributes.GenerateObservableObjectAttribute`: Implements the `IObservableObject` interface
- `MaSch.Core.Attributes.GenerateNotifyPropertyChangedAttribute`: Implements the `INotifyPropertyChanged` interface

Also you need to add the partial modifier to the class, so that it can be extended by the generator.

#### Example

Source:
``` C#
using MaSch.Core.Attributes;
using System.Windows;

[GenerateObservableObject]
public partial class InputMessageBox : Window
{
    public InputMessageBox()
    {
        InitializeComponent();
    }
}
```

Generated Code:
``` C#
partial class InputMessageBox : MaSch.Core.Observable.IObservableObject
{
    private System.Collections.Generic.Dictionary<string, MaSch.Core.Attributes.NotifyPropertyChangedAttribute> __attributes;
    private MaSch.Core.Observable.Modules.ObservableObjectModule __module;

    private System.Collections.Generic.Dictionary<string, MaSch.Core.Attributes.NotifyPropertyChangedAttribute> _attributes => __attributes ??= MaSch.Core.Attributes.NotifyPropertyChangedAttribute.InitializeAll(this);
    private MaSch.Core.Observable.Modules.ObservableObjectModule _module => __module ??= new MaSch.Core.Observable.Modules.ObservableObjectModule(this);

    /// <inheritdoc/>
    public event System.ComponentModel.PropertyChangedEventHandler PropertyChanged;

    /// <inheritdoc/>
    public virtual bool IsNotifyEnabled { get; set; } = true;

    /// <inheritdoc/>
    public virtual void SetProperty<T>(ref T property, T value, [System.Runtime.CompilerServices.CallerMemberName] string propertyName = null)
    {
        if (_attributes.ContainsKey(propertyName))
        {
            _attributes[propertyName].UnsubscribeEvent(this);
        }
        property = value;
        NotifyPropertyChanged(propertyName);
        if (_attributes.ContainsKey(propertyName))
        {
            _attributes[propertyName].SubscribeEvent(this);
        }
    }

    /// <inheritdoc/>
    public virtual void NotifyPropertyChanged([System.Runtime.CompilerServices.CallerMemberName] string propertyName = "", bool notifyDependencies = true)
    {
        if (IsNotifyEnabled)
        {
            PropertyChanged?.Invoke(this, new System.ComponentModel.PropertyChangedEventArgs(propertyName));
            if (notifyDependencies)
            {
                _module.NotifyDependentProperties(propertyName);
            }
        }
    }

    /// <inheritdoc/>
    public virtual void NotifyCommandChanged([System.Runtime.CompilerServices.CallerMemberName] string propertyName = "")
    {
        if (IsNotifyEnabled)
        {
            _module.NotifyCommandChanged(propertyName);
        }
    }
}
```

## ObservablePropertiesGenerator<a id="ObservablePropertiesGenerator"></a>

The `ObservablePropertiesGenerator` is used to generate properties that use functionality of the `IObservableObject` interface. It is intended to reduce boilerplate code mainly for ViewModels in Wpf applications.

To use the generator you need to create an interface that has the code attribute `MaSch.Core.Attributes.ObservablePropertyDefinition`. Then you need to add that interface to the list of implemented interfaces to the target class and add the `partial` modifier to the same class. Each property in the interface can have a `MaSch.Core.Attributes.ObservablePropertyAccessModifier` code attribute to set additional options for the specific property (e.g. setting the accessibility of the setter).

#### Example:

Source:
``` C#
using MaSch.Core.Attributes;
using MaSch.Core.Observable;
using MyApp.Models;
using System.Collections.Generic;

[ObservablePropertyDefinition]
internal interface IMainViewModel_Props
{
    [ObservablePropertyAccessModifier(SetModifier = AccessModifier.Private)]
    IList<ActivityTimeSlot> Activitys { get; }

    string CurrentActivityName { get; set; }
}

public partial class MainViewModel : ObservableObject, IMainViewModel_Props
{
    // [...]
}
```

Generated Code:
``` C#
partial class MainViewModel
{
    private System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> _activitys;
    [MaSch.Core.Attributes.ObservablePropertyAccessModifierAttribute(SetModifier = MaSch.Core.Attributes.AccessModifier.Private)]
    public System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> Activitys
    {
        get
        {
            var result = _activitys;
            OnGetActivitys(ref result);
            return result;
        }
        private set
        {
            var previous = _activitys;
            OnActivitysChanging(previous, ref value);
            SetProperty(ref _activitys, value);
            OnActivitysChanged(previous, value);
        }
    }
    [SuppressMessage("Style", "IDE0060:Remove unused parameter", Justification = "Partial Method!")]
    partial void OnGetActivitys(ref System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> value);
    [SuppressMessage("Style", "IDE0060:Remove unused parameter", Justification = "Partial Method!")]
    partial void OnActivitysChanging(System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> previous, ref System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> value);
    [SuppressMessage("Style", "IDE0060:Remove unused parameter", Justification = "Partial Method!")]
    partial void OnActivitysChanged(System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> previous, System.Collections.Generic.IList<MyApp.Models.ActivityTimeSlot> value);

    private string _currentActivityName;
    public string CurrentActivityName
    {
        get
        {
            var result = _currentActivityName;
            OnGetCurrentActivityName(ref result);
            return result;
        }
        set
        {
            var previous = _currentActivityName;
            OnCurrentActivityNameChanging(previous, ref value);
            SetProperty(ref _currentActivityName, value);
            OnCurrentActivityNameChanged(previous, value);
        }
    }
    [SuppressMessage("Style", "IDE0060:Remove unused parameter", Justification = "Partial Method!")]
    partial void OnGetCurrentActivityName(ref string value);
    [SuppressMessage("Style", "IDE0060:Remove unused parameter", Justification = "Partial Method!")]
    partial void OnCurrentActivityNameChanging(string previous, ref string value);
    [SuppressMessage("Style", "IDE0060:Remove unused parameter", Justification = "Partial Method!")]
    partial void OnCurrentActivityNameChanged(string previous, string value);
}
```

### ShimsGenerator<a id="ShimsGenerator"></a>

### SqlQueryAccessorGenerator<a id="SqlQueryAccessorGenerator"></a>

### WpfIconFontGenerator<a id="WpfIconFontGenerator"></a>

### WrapperClassGenerator<a id="WrapperClassGenerator"></a>
