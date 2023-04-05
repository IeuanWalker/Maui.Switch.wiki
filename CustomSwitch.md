The best place to learn how to create a new switch is by looking at the [examples](/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples).

These are the key things to know - 
- `BackgroundContent` is used to set the content of the switch
- `KnobContent` is used to set the content on the knob. The content on the knob is hidden/shown by utilising the `IsClippedToBounds` property.
So essentially, as the knob moves from one side to the other it is just revealing a different part of the content.
- The `SwitchPanUpdate` is used transition from true to false, i.e. color fading etc. 

### Properties
| Property | What it does | Extra info |
|---|---|---- |
| IsToggled | A `bool` to indicate the togles status of the switch | Default value is **false** |
| ToggleAnimationDuration | Used to set the duration of the toggle animation | Default value is **100** <br> To disble the animation set the value to `0` |
| HeightRequest | The Height of the switch  | Default value is **0** |
| WidthRequest | The width of the switch  | Default value is **0** |
| StrokeShape |  Is of type IShape, describes the shape of the switch. Learn more on [MS docs](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/border?view=net-maui-7.0) | Default is **new Rectangle()** |
| Stroke | Stroke, of type [Brush](https://learn.microsoft.com/en-us/dotnet/api/microsoft.maui.controls.brush), indicates the brush used to paint the border. Learn more on [MS docs](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/border?view=net-maui-7.0) | Default is **Brush.Default** |
| StrokeThickness | Is of type double, indicates the width of the border.  |  Default is **0** |
| BackgroundColor | The solid color of the switch | Default value is **Color.Default** |
| Background | The background for the switch, this is of type [Brush](https://learn.microsoft.com/en-us/dotnet/api/microsoft.maui.controls.brush), learn more on [MS docs](https://devblogs.microsoft.com/xamarin/xamarinforms-4-8-gradients-brushes/) | Default value is **Brush.Default** |
| BackgroundContent | Sets the content of the switch.  <br> See [examples](/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples) for an  idea how to utilise it  | Default value is **null** |
| KnobHeight | The height of the knob on the switch | Default value is **0** |
| KnobWidth | The width of the knob on the switch | Default value is **0** |
| KnobBackground | The background for the knob, this is of type [Brush](https://learn.microsoft.com/en-us/dotnet/api/microsoft.maui.controls.brush), learn more on [MS docs](https://devblogs.microsoft.com/xamarin/xamarinforms-4-8-gradients-brushes/) | Default value is **Brush.Default** |
| KnobBackgroundColor | The solid color of the knob | Default value is **Color.Default** |
| KnobStrokeShape | Is of type IShape, describes the shape of the knob. Learn more on [MS docs](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/border?view=net-maui-7.0) | Default is **new Rectangle()** |
| KnobStroke | Stroke, of type [Brush](https://learn.microsoft.com/en-us/dotnet/api/microsoft.maui.controls.brush), indicates the brush used to paint the border. Learn more on [MS docs](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/border?view=net-maui-7.0) | Default is **Brush.Default**  |
| KnobStrokeThickness | Is of type double, indicates the width of the border.  |  Default is **0**  |
| KnobContent | Sets the content of the knob.  <br> See [examples](/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples) for an  idea how to utilise it | Default value is **null** |
| HorizontalKnobMargin | Adds a margin to the max distance the knob can travel | Default value is **0** |
| KnobLimit | Used to calculate the knob position.  <br> See [examples](/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples) for an  idea how to utilise it | Default value is **KnobLimitEnum.Boundary** |





### Events
| Event | What it does 
|---|---|
| Toggled | Triggered when the switch is toggled |
| SwitchPanUpdate | Triggered when the switch is toggled or dragged. Used to handle the transition of the switch from one side to the other. <br> See [examples](/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples) for an  idea how to utilise it | 

### Commands
| Command | What it does 
|---|---|
| ToggledCommand | Triggered when the switch is toggled |


### Examples
#### iOS ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/IosSwitch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/IosSwitch.xaml.cs))
![iOS example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/iOS.gif)

#### Android ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/AndroidSwitch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/AndroidSwitch.xaml.cs))
![Android example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Android.gif)

#### Theme 1 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Theme1Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Theme1Switch.xaml.cs))
![Theme 1 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Theme1.gif)

#### Theme 2 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Theme2Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Theme2Switch.xaml.cs))
![Theme 2 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Theme2.gif)

#### Other 1 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other1Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other1Switch.xaml.cs))
![Other 1 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Other1.gif)

#### Other 2 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other2Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other2Switch.xaml.cs))
![Other 2 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Other2.gif)

#### Other 3 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other3Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other3Switch.xaml.cs))
![Other 3 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Other3.gif)

#### Other 4 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other4Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other4Switch.xaml.cs))
![Other 4 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Other4.gif)

#### Other 5 ([xaml](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other5Switch.xaml) / [code behind](https://github.com/IeuanWalker/Maui.Switch/tree/master/Demo/App/Controls/CustomSwitchExamples/Other5Switch.xaml.cs))
![Other 5 example](https://github.com/IeuanWalker/Maui.Switch/blob/master/Doc/Other5.gif)
