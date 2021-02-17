# ❗ Page is WIP ❗

# About

PixiEditor utilizes a quite complex undo system, yet easy to use after understanding a few concepts. The editor itself handles almost all the hard work and unless you are building some complex tool, implementing new things should come with ease.

# The UndoManager class

Generally, there are 3 methods, that you'll use while working with [UndoManager](https://github.com/PixiEditor/PixiEditor/blob/master/PixiEditor/Models/Controllers/UndoManager.cs).

- `AddUndoChange`
- `Undo`
- `Redo`

## `AddUndoChange`

This is a method that adds your change to [UndoManager](https://github.com/PixiEditor/PixiEditor/blob/master/PixiEditor/Models/Controllers/UndoManager.cs)

Example usage: 

```csharp
public int Number { get; set; }

public void ChangeNumber(int newNumber)
{
    UndoManager.AddUndoChange(new Change("Number", Number, newNumber, "Changed number", this));
    Number = newNumber;
}
```
---

There are 2 parameters, `Change change` and `bool invokedInsideSetter = false`.

- Change is a class that contains all the data about your undoable change.
- invokedInsideSetter is used to prevent infinite adding the same change when `AddUndoChange` is located inside the setter property of this change.

❌This Example will yield an infinite loop of adding changes to UndoManager❌

```csharp
private int number;
public int Number
{
    get => number;
    set
    {
        UndoManager.AddUndoChange(new Change("Number", number, value, "Changed number", this));
        number = value;
    }
}
```

✔️By setting `invokedInsideSetter` to `true` this problem is gone.✔️

```csharp
private int number;
public int Number
{
    get => number;
    set
    {
        UndoManager.AddUndoChange(new Change("Number", number, value, "Changed number", this), true);
        number = value;
    }
}
```

# Different types of Change

## Property-based change

This is the most basic change type. It sets the property value on `Undo` and `Redo`.

```csharp
public Change(string property, object oldValue, object newValue, string description = "", object root = null)
```

- `property` is the name of the property that is affected, dot format is supported (ex. `NumberStore.Number`)
- `oldValue` is the value before the property was changed
- `newValue` is the value after the property was changed
- `description` is the description of the change, it's just a documentation
- `root` is the parent class that contains property, default is null, which points to PixiEditor `UndoChanges` property containing class (while writing this doc, it's: `ViewModelMain.Current.UndoSubViewModel`)

[Example is shown above](#AddUndoChange)

## Process-based change

This type of change is significantly different from a property-based one. It doesn't set any values by itself, but rather executes a defined process (method/function/Action) on `Undo` and `Redo`.

```csharp
 public Change(Action<object[]> reverseProcess, object[] reverseArguments, Action<object[]> process, object[] processArguments, string description = "")
```

In this constructor, we have `reverseProcess`, `reverseArguments`, `process` and `processArguments`. The reverse process is a function that is called on `Undo` and the process is a function called on `Redo`. They both are Actions with `object[]` arguments. This kind of Undo is for more complex cases, where simple property changing isn't enough. PixiEditor mainly uses them, since working with images is a challenging task, and we do not store whole bitmaps in memory.

Example

```csharp

public WriteableBitmap Bitmap { get; set; }

public void SetBlackPixel(Coordinates position)
{
    object[] processArgs = new object[] { position };
    object[] reverseProcessArgs = new object[] { position, Colors.Red };
    UndoManager.AddUndoChange(new Change(RemovePixelProcess, reverseProcessArgs, SetPixelProcess, processArgs, "Set pixel to black"));
    SetPixelToBlack(position);
}

public void SetPixelToBlack(Coordinates position)
{
    Bitmap.SetPixel(pixelPosition.X, pixelPosition.Y, Colors.Black);
}

public void SetPixelProcess(object[] arguments)
{
    if (arguments.Length > 0 && arguments[0] is Coordinates pixelPosition)
    {
        SetPixelToBlack(pixelPosition);
    }
}

public void RemovePixelProcess(object[] arguments)
{
    if (arguments.Length > 1 && arguments[0] is Coordinates pixelPosition && arguments[1] is Color lastColor)
    {
        Bitmap.SetPixel(pixelPosition.X, pixelPosition.Y, lastColor);
    }
}
```

In this example, we are setting the pixel at some Coordinates to black, we have 2 methods that are used in undo, they are called processes, One is basically a wrapper for `SetPixelToBlack` with `object[] arguments` and second Undoes the setting pixel with `lastColor` which is red.

## StorageBasedChange

Some actions are unreversible, and cannot be recreated without saving the bitmap somewhere, that's where `StorageBasedChange` comes in. This change saves selected layers on the disk.

