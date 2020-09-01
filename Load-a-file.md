## Table of content
- [Introduction](#introduction)
  - [a. Required configuration](#a-required-configuration)
  - [b. How it works](#b-how-it-works)
- [Functions](#functions)
  - [a. ListViewContent](#a-listviewcontent)
****
## Introduction
### a. Required configuration

To use the following methods, you need to use the version 1.7 or higher of LeoCorpLibrary, and put this on top of your code file:

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
### b. How it works
To understand how the system works, read [save system](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/save-in-a-file). 

1. The system is going to read the file
2. The system is going to separate the elements
3. The system is going to separate the columns
4. From these informations, it will generate a `ListViewItem`.
5. Then it loads the `ListViewItem` inside the specified ListView.
## Functions
### a. ListViewContent
**This function is available in version 1.7 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | Compatibility |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

The `ListViewContent()` method enables you to load the content of a ListView from a file.
We recommand that you se these following parameters for your ListView:

- ``Details`` vue mode
- ``FullRowSelect`` = true

There is two variations of the method:

**Variation 1**
~~~ cs
LeoCorpLibrary.Load.ListViewContent(ListView listView1, string filePath) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | The ListView to load the content to |
| string | filePath | The file location where the content is |

**Variation 2**
~~~ cs
LeoCorpLibrary.Load.ListViewContent(ListView listView1, string filePath, string itemSplit, string columnSplit) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | ListView to load the content to |
| string | filePath | The file location where the content is |
| string | itemSplit | The element sparator |
| string | columnSplit | The column separator |

Here's an example of usage:

C#
~~~ cs
// Variation 1
LeoCorpLibrary.Load.ListViewContent(listView1, @"C:\content.txt");

// Variation 2
LeoCorpLibrary.Load.ListViewContent(listView1, @"C:\content.txt", "/*E*/", "/*C*/");
~~~
VB
~~~ vb
' Variation 1
LeoCorpLibrary.Load.ListViewContent(ListView1, "C:/content.txt")

' Variation 2
LeoCorpLibrary.Load.ListViewContent(ListVew1, "C:/content.txt", "/*E*/", "/*C*/")
~~~
> Note: in the examples, you might noticed that instead of simply writting `Load.ListViewContent`, it is writtent `LeoCorpLibrary.Load.ListViewContent`. This because of a conflict with `Load` which is an event in Windows Forms.

[Go to top](#table-of-content)