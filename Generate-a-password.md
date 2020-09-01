## Table of content
- [Introduction](#introduction)
- [Function](#function)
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
## Function
**Cette fonction est disponible dans les versions 1.4 et +.**

<details>
<summary>Compatibility</summary>

| Framework | Compatibility |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

TO generate a password, you need to call the ``Generate()`` (string) method, in:
``` cs
LeoCorpLibrary.Password.Generate()
```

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