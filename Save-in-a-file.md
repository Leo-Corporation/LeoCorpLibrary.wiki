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
Here's how the Save system works:

1. The system is going to separate the elements with a separator which is by default `(*E*)`.
2. The system is going to separate the elements' columns with a separator which is by default `(*C*)`
3. The system save this content in a specified file.

Here's an example of a file:
~~~
Test1(*C*)Test2(*C*)Test3(*E*)Test4(*C*)Test5(*C*)Test6(*E*)Test7(*C*)Test7(*C*)Test8(*E*)
~~~
> Note: You can save the file in any formats, even custom ones: The system desn't care.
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
Save.ListViewContent(ListView listview, string filePath) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | ListView where it's content needs to be saved |
| string | filePath | File location where to save the ListView's content |

**Variation 2**
~~~ cs
Save.ListViewContent(ListView listView, string filePath, string itemSplit, string columnSplit) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | ListView where it's content needs to be saved |
| string | filePath | File location where to save the ListView's content |
| string | itemSplit | Elements separator |
| string | columnSplit | Columns separator |

Here's an example of usage:

C#
~~~ cs
// Variation 1
Save.ListViewContent(listView1, @"C:\content.txt");

// Variation 2
Save.ListViewContent(listView1, @"C:\content.txt", "/*E*/", "/*C*/");
~~~
VB
~~~ vb
' Variation 1
Save.ListViewContent(ListView1, "C:/content.txt")

' Variation 2
Save.ListViewContent(ListVew1, "C:/content.txt", "/*E*/", "/*C*/")
~~~
[Go to top](#table-of-content)