Modeless window — a window that does not block Revit and other programs. Use the `-W modeless` parameter to create a modeless add-in.

Any changes to the model outside of the Revit context will throw an exception. Model changes must be called by the **Raise()** method of the **ExternalEvent** class.

The templates provide simple and easily extensible calls to external events with support for parameters.

## Usage

- Create a handler inherited from the **BaseEventHandler** class.
- Override the **Execute** method and write your code in it that modifies the Revit model.
- In the **IExternalCommand** or **IExternalApplication** class (for handlers used by multiple external commands), create a **static** instance of your new handler.
- Call `Command.EventHandler.Raise()` in your code, where:
    - `Command` - command inherited from **IExternalCommand**
    - `EventHandler` - event handler inherited from **BaseEventHandler**

Optional:

- Add properties or create an overloaded **Raise** method to support parameters in your handler.

All the necessary files have already been added to the templates, so you can do the new handlers in the same way.

## Examples

### Commands/Handlers/CommandEventHandler.cs

Implementing an external event without parameters.

```c#
public class CommandEventHandler : BaseEventHandler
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
public class CommandEventHandler : BaseEventHandler
{
    private ElementId _elementId;
    public override void Execute(UIApplication app)
    {
        TransactionManager.CreateTransaction(RevitApi.Document, "Transaction", () =>
        {
            RevitApi.Document.Delete(_elementId);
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
public class CommandEventHandler : BaseEventHandler
{
    public ElementId ElementId { get; set; }
    public override void Execute(UIApplication app)
    {
        TransactionManager.CreateTransaction(RevitApi.Document, "Transaction", () =>
        {
            RevitApi.Document.Delete(ElementId);
        });
    }
}
```

### Commands/Command.cs

A static handler instance has been added to the class. To call an external event, you need to refer to this field from your code. You can add as many handlers as you need.

```c#
public class Command : IExternalCommand
{
    public static readonly CommandEventHandler EventHandler = new();
    public Result Execute(ExternalCommandData commandData, ref string message, ElementSet elements)
    {
    }
}
```

### Call from code

Call without parameters.

```c#
public RelayCommand ViewModelCommand => new(_ =>
{
    Task.Run(() =>
    {
        Command.EventHandler.Raise();
    });
});
```

For the variant with the overloaded **Raise** method.

```c#
public RelayCommand ViewModelCommand => new(_ =>
{
    Task.Run(() =>
    {
        Command.EventHandler.Raise(elementId);
    });
});
```

For variant with public **properties**.

```c#
public RelayCommand ViewModelCommand => new(_ =>
{
    Task.Run(() =>
    {
        Command.EventHandler.ElementId = elementId;
        Command.EventHandler.Raise();
    });
});
```