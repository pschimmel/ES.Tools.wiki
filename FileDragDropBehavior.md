# FileDragDropBehavior

Namespace: **ES.Tools.Behaviors**

The **TextBoxBehavior** is an extension for WPF *TextBox*es.

### IsFileDragDropEnabled

Set the *IsFileDragDropEnabled* attached dependency property to *true* to enable file drag and drop.

### FileDragDropTarget

Bind the *FileDragDropTarget* attached dependency property to the target of the drop operation. The target must implement *IFileDragDropTarget*.

### Usage

Use the attached properties on a control to enable the drop operation support and bind the drop target:

``` XML
<TextBox AllowDrop="True"
         behaviors:FileDragDropBehavior.FileDragDropTarget="{Binding FileViewModel}"
         behaviors:FileDragDropBehavior.IsFileDragDropEnabled="True"
         Text="{Binding FileViewModel.FilePath}" />
```

Here's an easy example drop target implementation:

``` CSharp
public class FileViewModel : ViewModel, IFileDragDropTarget
{
  private string _path;

  public string FilePath
  {
    get => _path;
    set
    {
      if (_path != value)
      {
        _path = value;
        OnPropertyChanged(nameof(FilePath));
      }
    }
  }

  public bool AllowDrop(string[] filePaths)
  {
    return filePaths.Length > 0 && filePaths.Any(x => string.Equals(Path.GetExtension(x), ".txt", StringComparison.InvariantCultureIgnoreCase));
  }

  public void OnFileDrop(string[] filePaths)
  {
    FilePath = filePaths.First(x => string.Equals(Path.GetExtension(x), ".txt", StringComparison.InvariantCultureIgnoreCase));
  }
}
```