## Table of content
- [Introduction](#introduction)
- [WinFormsHelpers](#winformshelpers)
  - [a. CenterControlOnForm](#a-centercontrolonform)
  - [b. CenterFormOnScreen](#b-centerformonscreen)
- [ControlAlignement](#controlalignement)
****
## Introduction
To use these methods and features, do not forget to put this line of code on top of your code file:

C#
~~~ cs
using LeoCorpLibrary.UI;
~~~
VB
~~~ vb
Imports LeoCorpLibrary.UI
~~~
## WinFormsHelpers
### a. CenterControlOnForm
**This function is available in version 2.3 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `CenterControlOnForm()` method allows you to center a `Control` inside a `Form`.

It's in:
~~~ cs
LeoCorpLibrary.UI.WinFormsHelpers.CenterControlOnForm()
~~~

It has two variations:

**Variation 1**
~~~ cs
WinFormsHelpers.CenterControlOnForm(Control control, Form form) {...}
~~~

| Value | Argument | Description |
| :----: | :-------: | :---------: |
| Control | control | The control to center |
| Form  | form | The form where the control is going to be center |

**Variation 2**
~~~ cs
WinFormsHelpers.CenterControlOnForm(Control control, Form form, ControlAlignement controlAlignement) {...}
~~~

| Value | Argument | Description |
| :----: | :-------: | :---------: |
| Control | control | The control to center |
| Form  | form | The form where the control is going to be center |
| [ControlAlignement](#controlalignement) | controlAlignement | The alignement of the control (``Vertical``, ``Horizontal`` or ``Both``) |

Here's an example of usage:

C#
~~~ cs
// Variation 1
Label label = new Label();
label.Text = "Hi!";
WinFormsHelpers.CenterControlOnForm(label, this); // "this" is the current object, here, it's a Form

// Variation 2
WinFormsHelpers.CenterControlOnForm(label, this, VerticalAlignement.Vertical); // Center the label vertically
~~~
VB
~~~ vb
' Variation 1
Dim label As Label = New Label()
label.Text = "Hi!"
WinFormsHelpers.CenterControlOnForm(label, Me) ' "Me" is the current object, here, it's a Form

' Variation 2
WinFormsHelpers.CenterControlOnForm(label, this, VerticalAlignement.Vertical) ' Center the label vertically
~~~
[Go to top](#table-of-content)

### b. CenterFormOnScreen
**This function is available in version 2.3 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `CenterFormOnScreen()` method allows you to center a `Form` inside the primary `Screen`.

It's in:
~~~ cs
LeoCorpLibrary.UI.WinFormsHelpers.CenterFormOnScreen()
~~~

It has one argument:

| Value | Argument | Description |
| :----: | :-------: | :---------: |
| Form | form | The Form to center inside a Screen |

Here's an example of usage:

C#
~~~ cs
WinFormsHelpers.CenterFormOnScreen(this); // Center the form
~~~
VB
~~~ vb
WinFormsHelpers.CenterFormOnScreen(Me) ' Center the form
~~~
[Go to top](#table-of-content)

## ControlAlignement
``ControlAlignement`` is an enumeration which has three elements:
- Horizontal
- Vertical
- Both

This enumeration can be used in the [``CenterControlOnForm()``](#a-centercontrolonform) method.


[Go to top](#table-of-content)