## Table of content
- [Introduction](#introduction)
- [ColorsConverter](#colorconverter)
  - [RGBInvalidValueException](#rgbinvalidvalueexception)
  - [HEXInvalidValueException](#hexinvalidvalueexception)
- [GuidGenerator](#guidgenerator)
  - [InvalidGuidLenghtException](#invalidguidlenghtexception)
****
## Introduction
This page explain a bit more about LeoCorpLibrary's custom exceptions.

Do not forget to put this line of code on top of your code file:

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
[Go to top](#table-of-content)
## ColorsConverter
In this section, you will find all exceptions thrown when a problem occurs
### RGBInvalidValueException

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This exception is thrown when a value `int` for instance, doesn't have a valid RGB format: The number must be between 0 and 255 *included*.

It's in:
~~~ cs
LeoCorpLibrary.Exceptions.RGBInvalidValueException
~~~

Here's an example of usage:

C#
~~~ cs
throw new RGBInvalidValueException("Message here");
~~~
VB
~~~ vb
Throw New RGBInvalidValueException("Message here")
~~~
[Go to top](#table-of-content)
### HEXInvalidValueException

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This exception is thrown when a `string` doesn't have a valid HEX format.

It's in:
~~~ cs
LeoCorpLibrary.Exceptions.HEXInvalidValueException
~~~
Here's an example of usage:

C#
~~~ cs
throw new HEXInvalidValueException("Message here");
~~~
VB
~~~ vb
Throw New HEXInvalidValueException("Message here")
~~~
[Go to top](#table-of-content)

## GuidGenerator
### InvalidGuidLenghtException

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This exception is thrown when the specified lenght for a Guid is invalid. A valid Guid lenght is an integer between **1** and **32**. The default lenght is **32**.

It's in:
~~~ cs
LeoCorpLibrary.Exceptions.InvalidGuidLenghtException
~~~

Here's an example of usage:

C#
~~~ cs
throw new InvalidGuidLenghtException("Message here");
~~~
VB
~~~ vb
Throw New InvalidGuidLenghtException("Message here")
~~~
[Go to top](#table-of-content)