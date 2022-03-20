# Converters
Namespace: **ES.Tools.Converters**

## BooleanToVisibilityConverter

Converts a boolean value into a *System.Windows.Visibility*. Optionally set the binding parameter to the false value (Collapsed by default). 

## ColorToStringConverter

Converts a WPF *System.Windows.Media.Color* into a string and back. This can be used for example to bind a color to a *Model* or *ViewModel* property that can only contain string values. e.g. for saving in files or databases.

## DateTimeToTimeSpanConverter

Converts a *System.DateTime* into a *System.TimeSpan*. This can be used for data binding when the model property has to be a *System.DateTime*.

## InverseBooleanToVisibilityConverter

Converts a boolean value into a *System.Windows.Visibility*. Inverse version. True means invisble. Optionally set the binding parameter to the true value (Collapsed by default). 

## IsNotNullConverter

Converts the availability of an object into a boolean value. Only possible for one way bindings.

## IsNullConverter

Converts the availability of an object into a boolean value. Only possible for one way bindings.

## NegationConverter

Negates a boolean value.

## TextTrimmingConverter

Converts a string into a string with a limited number of characters. If the text exceeds the number of characters "..." is added.
