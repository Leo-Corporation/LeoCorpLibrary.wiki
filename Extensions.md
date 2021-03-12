## Table of content
- [Introduction](#introduction)
- [String Extensions](#string-extensions)
  - [a. CountWords](#a-countwords)
  - [b. Encrypt](#b-encrypt)
  - [c. Decrypt](#c-decrypt)
  - [d. UpperFirstLetter](#d-upperfirstletter)
  - [e. UpperLettersAt](#e-upperlettersat)
  - [f. IsEndingWithSamePunctuation](#f-isendingwithsamepunctuation)
- [Int Extensions](#int-extensions)
  - [a. IsEven](#a-iseven)
  - [b. ToDouble](#b-todouble)
- [Arrays Extensions](#arrays-extensions)
  - [a. Append](#a-append)
  - [b. RemoveItem](#b-removeitem)

## Introduction
Since the version 2.5.0.2020 of LeoCorpLibrary, a new namespcae has been added: `LeoCorpLibrary.Extensions`. In this namespace, there is extensions for common types such as `string`, ``int``, ``arrays``...

If you wanna use those extensions, import the namespace:

C#
~~~ cs
using LeoCorpLibrary.Extensions;
~~~
VB
~~~ vb
Import LeoCorpLibrary.Extensions
~~~

## String Extensions
### a. CountWords
**This function is available in version 2.5 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `CountWords()` method allows you to get the number of words in a `string`. Returns an ``int`` value.

It's in:
~~~ cs
LeoCorpLibrary.Extensions.StringExtensions.CountWords()
~~~

This method has two variation:

**Variation 1**

This first variation doesn't take any argument.

**Variation 2**
This method has one argument: 

| Value | Argument | Description |
| :----: | :-------: | :---------: |
| string[] | wordSeparator | The separator of the words. Example: ``", ; : ! ? .  "`` |

Here's an example of usage:

C#
~~~ cs
// Variation 1
int numberOfWords = "Hello, this is a test sentence!".CountWords();

// Variation 2
string[] wordSeparator = { " ", ",", ":", "!", "?", ";", "." };
int numberOfWords = "Hello, this is a test sentence!".CountWords(wordSeparator);
~~~
VB
~~~ vb
' Variation 1
Dim numberOfWords As Integer = "Hello, this is a test sentence!".CountWords()

' Variation 2
Dim wordSeparator As String() = {" ", ",", ":", "!", "?", ";", "."}
Dim numberOfWords As Integer = "Hello, this is a test sentence!".CountWords(wordSeparator)
~~~
[Go to top](#table-of-content)
### b. Encrypt
**This function is available in version 2.6 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `Encrypt()` method allows you to encrypt a `string`. It returns a `string` value.

This method has a few arguments:
| Type | Argument | Description | 
| :--: | :-------: | :---------: |
| string | source | The string to encrypt |
| string | key | The key that will be used to encrypt and decrypt the string |

Here's an example of usage:

C#
~~~ cs
string s = "Hello!";
string encrypted = LeoCorpLibrary.Crypt.Encrypt(s, "ABC123");

// Output: jqPW4uxt8hk=
~~~
VB
~~~ vb
Dim s As String = "Hello!"
Dim encrypted As String = LeoCorpLibrary.Crypt.Encrypt(s, "ABC123")

' Output: jqPW4uxt8hk=
~~~
[Go to top](#table-of-content)
### c. Decrypt
**This function is available in version 2.6 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `Decrypt()` method allows you to decrypt an encrypted string. It returns a `string` value.

This method has a few arguments:
| Type | Argument | Description | 
| :--: | :-------: | :---------: |
| string | encrypt | The encrypted string |
| string | key | The key that will be used to encrypt and decrypt the string |

Here's an example of usage:

C#
~~~ cs
string encrypted = "jqPW4uxt8hk=";
string decrypted = LeoCorpLibrary.Crypt.Decrypt(encrypted, "ABC123");

// Output: Hello!
~~~
VB
~~~ vb
Dim encrypted As String = "jqPW4uxt8hk="
Dim decrypted As String = LeoCorpLibrary.Crypt.Decrypt(encrypted, "ABC123")

' Output: Hello!
~~~
[Go to top](#table-of-content)
### d. UpperFirstLetter
**This function is available in version 3.2 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `UpperFirstLetter()` method allows you to upper the first letter of a `string`. It returns a `string` value.

Here's an example of usage:

C#
~~~ cs
string helloMsg = "hello, this is a test"; // String
Console.WriteLine(helloMsg.UpperFirstLetter());

// Output:
// Hello, this is a test
~~~
VB
~~~ vb
Dim helloMsg As String = "hello, this is a test" ' String
Console.WriteLine(helloMsg.UpperFirstLetter())

' Output:
' Hello, this is a test
~~~
[Go to top](#table-of-content)
### e. UpperLettersAt
**This function is available in version 3.4 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This method allows you to upper letters from a starting index, and an end index. It returns a `string` value.

This method has a few arguments:
| Type | Argument | Description | 
| :--: | :-------: | :---------: |
| int | startIndex | The position where letters should start be in upper case |
| int | endIndex | The position where letters should stop be in upper case|

Here's an example of usage:

C#
~~~ cs
string s = "I want leocorplibrary in upper case".UpperLettersAt(7, 20);
// Value of s:
// "I want LEOCORPLIBRARY in upper case"
~~~
VB
~~~ vb
Dim s As String = "I want leocorplibrary in upper case".UpperLettersAt(7, 20)
' Value of s:
' "I want LEOCORPLIBRARY in upper case"
~~~
[Go to top](#table-of-content)
### f. IsEndingWithSamePunctuation
**This function is available in version 3.4 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

This method allows you to compare if two `string` values are ending with the same punctuation. It returns a `bool` value.

**Variation 1**

~~~ cs
IsEndingWithSamePunctuation(string stringToCheck) {...}
~~~

This first variation has one argument:
| Type | Argument | Description | 
| :--: | :-------: | :---------: |
| string | stringToCheck | The string to compare |

**Variation 2**

~~~ cs
IsEndingWithSamePunctuation(string stringToCheck, string punctuationToCheck) {...}
~~~

This second variation has two arguments:
| Type | Argument | Description | 
| :--: | :-------: | :---------: |
| string | stringToCheck | The string to compare |
| string | punctuationToCheck | The punctuation sign to check for |

Here's an example of usage:

C#
~~~ cs
// Variation 1

string a = "This is a test sentence.";
string b = "This is an another test sentence.";

a.IsEndingWithSamePunctuation(b); // Returns true

// Variation 2

a.IsEndingWithSamePunctuation(b, "."); // Returns true
~~~
VB
~~~ vb
' Variation 1

Dim a As String = "This is a test sentence."
Dim b As String = "This is an another test sentence."

a.IsEndingWithSamePunctuation(b) ' Returns true

' Variation 2

a.IsEndingWithSamePunctuation(b, ".") ' Returns true
~~~
[Go to top](#table-of-content)
## Int Extensions
### a. IsEven
**This function is available in version 2.5 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `IsEven()` method allows you to know if a specic `int` is even. Returns a `bool` value.

It's in:
~~~ cs
LeoCorpLibrary.Extensions.IntExtensions.IsEven()
~~~

This method doesn't take any argument.

Here's an example of usage:

C#
~~~ cs
bool even = 12.IsEven(); // Returns true
bool odd = 11.IsEven(); // Returns false
~~~
VB
~~~ vb
Dim even As Boolean = 12.IsEven() ' Returns true
Dim odd As Boolean = 11.IsEven() ' Returns false
~~~
[Go to top](#table-of-content)
### b. ToDouble
**This function is available in version 2.5 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `ToDouble()` method allows you to convert an `ìnt` value to a ``double`` value. Returns a ``double`` value.

It's in:
~~~ cs
LeoCorpLibrary.Extensions.IntExtensions.IsEven()
~~~

This method doesn't take any argument.

Here's an example of usage:

C#
~~~ cs
int a = 15;
int b = 2;
double result = a.ToDouble() / b.ToDouble();
~~~
VB
~~~ vb
Dim a As Integer = 15
Dim b As Integer = 2
Dim result As Double = a.ToDouble() / b.ToDouble()
~~~
[Go to top](#table-of-content)
## Arrays Extensions
### a. Append
**This function is available in version 2.5 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `Append()` method allows you to append an item or multiple items to an array. Returns a `T[]` value.

It's in:
~~~ cs
LeoCorpLibrary.Extensions.ArrayExtensions.Append()
~~~

This method has two variations:

**Variation 1**
| Value | Argument | Description |
| :----: | :-------: | :---------: |
| T | item | The item which is going to be append in the array |

**Variation 2**
| Value | Argument | Description |
| :----: | :-------: | :---------: |
| params T[] | items | The items which are going to be append in the array |

Here's an example of usage:

C#
~~~ cs
// Variation 1
int[] numbers = { 1, 2, 3, 4 };
int[] appendNumbers = numbers.Append(5);
// appendNumbers: { 1, 2, 3, 4, 5 }

// Variation 2
int[] numbers = { 1, 2, 3, 4 };
int[] appendNumbers = numbers.Append(5, 6);
// appendNumbers: { 1, 2, 3, 4, 5, 6 }
~~~
VB
~~~ vb
' Variation
Dim numbers As Integer() = {1, 2, 3, 4}
Dim appendNumbers As Integer() = numbers.Append(5)
' appendNumbers: { 1, 2, 3, 4, 5 }

' Variation 2
Dim numbers As Integer() = {1, 2, 3, 4}
Dim appendNumbers As Integer() = numbers.Append(5, 6)
' appendNumbers: { 1, 2, 3, 4, 5, 6 }
~~~
[Go to top](#table-of-content)
### b. RemoveItem
**This function is available in version 2.5 and higher.**

<details>
<summary>Compatibility</summary>

| Framework | LeoCorpLibrary | LeoCorpLibrary.Core |
| :-------: | :------------: | :-----------------: |
| .NET 5 | ✔ | ✔ |
| .NET Core 3.1 | ✔ | ✔ |
| .NET Framework 4.7.2 | ✔ | ✔ |
| .NET Framework 4.5 | ❌ | ✔ |

</details>

The `RemoveItem()` method allows you to remove a specific item from an array. It returns a `T[]` value.

It's in:
~~~ cs
LeoCorpLibrary.Extensions.ArrayExtensions.RemoveItem()
~~~

This method has two variations:

**Variation 1**
| Value | Argument | Description |
| :----: | :-------: | :---------: |
| T | item | The item to remove |

**Variation 2**
| Value | Argument | Description |
| :----: | :-------: | :---------: |
| params T[] | items | The items to remove |

Here's an example of usage:

C#
~~~ cs
// Variation 1
int[] numbers = { 1, 2, 3, 4, 5 };
int[] remove = numbers.RemoveItem(5);
// remove: { 1, 2, 3, 4 }

// Variation 2
int[] numbers = { 1, 2, 3, 4, 5 };
int[] remove = numbers.RemoveItem(5, 3);
// remove: { 1, 2, 4 }
~~~
VB
~~~ vb
' Variation 1
Dim numbers As Integer() = {1, 2, 3, 4, 5}
Dim remove As Integer() = numbers.RemoveItem(5)
' remove: { 1, 2, 3, 4 }

' Variation 2
Dim numbers As Integer() = {1, 2, 3, 4, 5}
Dim remove As Integer() = numbers.RemoveItem(5, 3)
' remove: { 1, 2, 4 }
~~~
[Go to top](#table-of-content)