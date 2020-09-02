# Getting started with source code guide

## Important information

Want to make something cool huh? Great! But first, you need to know a few things.

* PixiEditor is written in C#
* PixiEditor is built in .NET Core 3.1 WPF framework
* We use the MVVM design pattern.

Everyone can find something for themselves. From easy things, to hard.

PixiEditor is a complex application, so it's important to follow some rules, to ensure quality and maintainability.

Most important is the MVVM design pattern. Separating UI from logic is crucial. However, we accept some exceptions to that. For example, building **simple** user controls or dialogs can hold logic in code-behind, building ViewModel is unnecessary, but there is no clear border, it all depends on complexity.

## Code main points

[ViewModelMain](https://github.com/PixiEditor/PixiEditor/blob/master/PixiEditor/ViewModels/ViewModelMain.cs) is considered entry point of program. It is a DataContext to MainWindow, all initialization happens there.

## List of useful guides

[Building a Tool](https://github.com/PixiEditor/PixiEditor/wiki/Building-a-Tool) - Covers basics of the tool system.

[Toolbars](https://github.com/PixiEditor/PixiEditor/wiki/Toolbars) - How they work and how to create them

## Got stuck?

We are continuously expanding docs, so expect more materials there, and of course, you are more than welcome to contribute!

If you have any questions, don't hesitate to ask us on [Discord](https://discord.com/invite/qSRMYmq)