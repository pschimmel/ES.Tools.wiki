# SharedResourceDictionary
Namespace: **ES.Tools.UI**

The **SharedResourceDictionary** is an extended *ResourceDictionary*. It will load the content of the dictionary only once and create an internal cache.

### Usage

Just use it the same way you would use a standard *ResourceDictionary* when refering to another .xaml resource file:

``` XML
<Window.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
      <infrastructure:SharedResourceDictionary Source="pack://application:,,,/NAS.View;component/MainResources.xaml" />
    </ResourceDictionary.MergedDictionaries>
  </ResourceDictionary>
</Window.Resources>
```