1. Install the [NuGet package](https://www.nuget.org/packages/IeuanWalker.Maui.Switch) into your shared project project
```
Install-Package IeuanWalker.Maui.Switch
```

2. Initializing the package
First the using statement needs to be added to the top of your MauiProgram.cs file
```csharp
using IeuanWalker.Maui.Switch;
```

Then call `UseSwitch()` on the `MauiAppBuilder` 
```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseCustomSwitch()
```