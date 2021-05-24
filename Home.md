# ES.Tools

## Basic Tools (*ES.Tools.Core*)

### Infrastructure

- [**Services**](Services) - Singleton class that globally manages service classes.
- [**TempServiceReplacement**](TempServiceReplacement) - Utility class that temporarily replaces services, e.g. for unit testing.
- [**Utilities**](Utilities) - Useful tools and extensions.

### MVVM

- [**ActionCommand**](ActionCommand) - *ICommand* implementation, updating automatically when the *CanExecute* changes.
- [**NotifyObject**](NotifyObject) - Basic abstract implementation of *INotifyPropertyChanged*.
- [**ViewFactory**](ViewFactory) - Singleton class that manages the dependency between *ViewModel* and *View*.
- [**ViewModel**](ViewModel) - Basic abstract implementation of a *ViewModel*. Inherits from *NotifyObject* and implements *IDisposable*.
- [**ViewModelExtensions**](ViewModelExtensions) - Helpful extension methods that can be use in the context of *ViewModels*.

## Controls (*ES.Tools*)

### Adorners

- [**ControlAdorner**](ControlAdorner) - Adorner that renders any control.
- [**DataTemplateAdorner**](DataTemplateAdorner) - Adorner that will take a *DataTemplate* and a data object to render the adorner.

### Behaviors

- [**AutoScrollToCurrentItemBehavior**](AutoScrollToCurrentItemBehavior) - Tries to bring the current item into the view. Works with any *Selector* control. 
- [**TextBoxBehavior**](TextBoxBehavior) - Use the property *SelectAllTextOnFocus* to automatically select the whole text when the control is focused. 
- [**PasswordBoxBehavior**](PasswordBoxBehavior) - Same as *TextBoxBehavior*, but for the WPF *PasswordBox* control.
 
### Controls

- [**Accordion**](Accordion) - *Accordion* control that contains headered items that can be collapsed and expanded.
- [**AnimatedProgressBar**](AnimatedProgressBar) - *ProgressBar* where the steps in between are animated.
- [**AutoGrayableImage**](AutoGrayableImage) - *Image* control that automatically turns itself into a gray scale image when disabled.
- [**CustomItemsControl**](CustomItemsControl) - *ItemsControl* that uses a *ContentControl* as item container. This enables implicit *ViewModel* data templates.
- [**Donut**](Donut) - Simple control that looks like a donut. 
- [**DonutSegment**](DonutSegment) - Simple control that looks like a segment of a donut. 
- [**Gauge**](Gauge) - Control that looks like a real gauge with indicator, warning and error areas. 
- [**Indicator**](Indicators) - Control that looks like a pin. 
- [**Meter**](Meter) - Control that looks like a vertical or horizontal meter with an indicator. 
- [**OfficeSlider**](OfficeSlider) - Restyling of the WPF slider that it looks more similar to the slider in Office applications.
- [**PieSegment**](PieSegment) - Simple control that looks like a segment of a pie.
- [**ProgressCircle**](ProgressCircle) - A simple circular progress bar.
- [**Switch**](Switch) - A switch button control.

### Converters

- [**BooleanToVisibilityConverter**](Converters) - Converts a boolean value to a *System.Windows.Visibility*.
- [**ColorToStringConverter**](Converters) - Converts a WPF *System.Windows.Media.Color* to a string and back.
- [**DateTimeToTimeSpanConverter**](Converters) - Converts a *System.DateTime* into a *System.TimeSpan*. This can be used for data binding when the model property has to be a *System.DateTime*.
- [**TextTrimmingConverter**](Converters) - Converts a string into a string with a limited number of characters. If the text exceeds the number of characters "..." is added.

### Effects

- [**GrayscaleEffect**](GrayscaleEffect) - WPF *Effect* that turns the control into a monochrome colored control.

### UI

- [**DependencyPropertyWatcher**](DependencyPropertyWatcher) - Watches a dependency property and casts an event when the value changes.
- [**DispatcherWrapper**](DispatcherWrapper) - Wrapper that wraps a WPF dispatcher. In unit tests you can easily replace the default dispatcher by a mocked implementation for testing.
- [**TreeHelper**](TreeHelper) - Extension methods that help navigate the WPF visual tree and logical tree.elcome to the ES.Tools wiki!
