## Table of content
- [Introduction](#introduction)
- [Functions](#functions)
  - [a. Generate](#a-generate)
    - [Generate(lenght, chars, separator)](#generatelenght-chars-separator)
    - [Generate(lenght, passwordPresets)](#generatelenght-passwordpresets)
  - [b. GenerateAsync](#b-generateasync)
    - [GenerateAsync(lenght, chars, separator)](#generateasynclenght-chars-separator)
    - [GenerateAsync(lenght, passwordPresets)](#generateasynclenght-passwordpresets)
****
## Introduction
To generate a password using LeoCorpLibrary, you must include this line of code on top of your code file:

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
## Functions
### a. Generate
To generate a password, you need to call the ``Generate()`` method, in:
``` cs
LeoCorpLibrary.Password.Generate()
```
It returns a `string` value. This method has two variations.

#### Generate(lenght, chars, separator)
**This method is available in version 1.4 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This method has a few parameters:
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| int | lenght | Lenght of the password | 10
| string | chars | Characters that are used to generate the password | "a,b,c,d"
| string | separator | Separator | ","

Here's an example of usage:

C#
~~~ cs
Console.WriteLine(Password.Generate(10, "a,b,c,d", ","));
~~~
VB
~~~ vb
Console.WriteLine(Password.Generate(10, "a,b,c,d", ","))
~~~
[Go to top](#table-of-content)
#### Generate(lenght, passwordPresets)
**This method is available in version 2.4 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This method has a few parameters:
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| int | lenght | Lenght of the password | 10
| PasswordPresets | passwordPresets | The preset used for the password generation | PasswordPresets.Simple

Here's an example of usage:

C#
~~~ cs
Console.WriteLine(Password.Generate(10, PasswordPresets.Simple));
~~~
VB
~~~ vb
Console.WriteLine(Password.Generate(10, PasswordPresets.Simple))
~~~
[Go to top](#table-of-content)
### b. GenerateAsync
To generate a password, you need to call the ``GenerateAsync()`` method, in:
``` cs
LeoCorpLibrary.Password.GenerateAsync()
```
It returns a `Task<string>` value. This method has two variations.

#### GenerateAsync(lenght, chars, separator)
**This method is available in version 2.4 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This method has a few parameters:
| Type | Parameter | Description | Example |
| :--: | :-------: | :---------: | :-----: |
| int | lenght | Lenght of the password | 10
| string | chars | Characters that are used to generate the password | "a,b,c,d"
| string | separator | Separator | ","

Here's an example of usage:

C#
~~~ cs
Console.WriteLine(await Password.GenerateAsync(10, "a,b,c,d", ","));
~~~
VB
~~~ vb
Console.WriteLine(Await Password.GenerateAsync(10, "a,b,c,d", ","))
~~~
[Go to top](#table-of-content)
#### GenerateAsync(lenght, passwordPresets)
**This method is available in version 2.4 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This method has a few parameters:
| Type | Parameter | Description | Example |
| :--: | :-------: | :---------: | :-----: |
| int | lenght | Lenght of the password | 10
| PasswordPresets | passwordPresets | The preset used for the password generation | PasswordPresets.Simple

Here's an example of usage:

C#
~~~ cs
Console.WriteLine(await Password.GenerateAsync(10, PasswordPresets.Simple));
~~~
VB
~~~ vb
Console.WriteLine(Await Password.GenerateAsync(10, PasswordPresets.Simple))
~~~
[Go to top](#table-of-content)