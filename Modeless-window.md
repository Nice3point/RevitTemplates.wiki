Modeless window — a window that does not block Revit and other programs.

Any changes to the model outside the Revit context will throw an exception. Model changes must be called by the **Raise()** method of the **ExternalEvent** class.

The templates provide simple and easily extensible calls to external events with support for parameters.

## Remarks

In the latest versions, ExternalEventHandler has been moved to the [RevitToolkit](https://github.com/Nice3point/RevitToolkit#ExternalEvents) library.

## Usage

- Create a handler inherited from the **ExternalEventHandler** class.
- Override the **Execute** method and write your code in it that modifies the Revit model.
- In the **ExternalCommand** or another class that is in the context of the Revit api, create instance of your new handler.
- Call `Raise()` method in your code

Optional:

- Add properties or create an overloaded **Raise** method to support parameters in your handler.

All the necessary files have already been added to the templates, so you can do the new handlers in the same way.

## Examples

Implementing an external event without parameters.

```c#
public class CommandEventHandler : ExternalEventHandler
{
    public override void Execute(UIApplication app)
    {
        TransactionManager.CreateTransaction(RevitApi.Document, "Transaction", () =>
        {
            RevitApi.Document.Delete(new ElementId(102322));
        });
    }
}
```

Implementing an external event using the **Raise** method overload.

```c#
public class CommandEventHandler : ExternalEventHandler
{
    private ElementId _elementId;
    public override void Execute(UIApplication app)
    {
        var document = app.ActiveUIDocument.Document;
        TransactionManager.CreateTransaction(RevitApi.Document, "Transaction", () =>
        {
            document.Delete(_elementId);
        });
    }

    public void Raise(ElementId elementId)
    {
        _elementId = elementId;
        Raise();
    }
}
```

Implementation of an external event with the addition of public **properties**.

```c#
public class CommandEventHandler : ExternalEventHandler
{
    public ElementId ElementId { get; set; }
    public override void Execute(UIApplication app)
    {
        var document = app.ActiveUIDocument.Document;
        TransactionManager.CreateTransaction(RevitApi.Document, "Transaction", () =>
        {
            document.Delete(ElementId);
        });
    }
}
```

### Call from code

```c#
public class Command : ExternalCommand
{
    public static readonly CommandEventHandler EventHandler = new();
    public override void Execute()
    {
        var eventHandler = new CommandEventHandler();
        eventHandler.Raise();
    }
}
```

Call without parameters.

```c#
public CommandEventHandler CommandEventHandler { get; }

public AsyncRelayCommand ViewModelCommand => new(async () =>
{
    await Task.Run(() =>
    {
        CommandEventHandler.Raise();
    });
});
```

For the variant with the overloaded **Raise** method.

```c#
public CommandEventHandler CommandEventHandler { get; }

public AsyncRelayCommand ViewModelCommand => new(async () =>
{
    await Task.Run(() =>
    {
        CommandEventHandler.Raise(elementId);
    });
});
```

For variant with public **properties**.

```c#
public CommandEventHandler CommandEventHandler { get; }

public AsyncRelayCommand ViewModelCommand => new(async () =>
{
    await Task.Run(() =>
    {
        CommandEventHandler.ElementId = elementId;
        CommandEventHandler.Raise();
    });
});
```