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