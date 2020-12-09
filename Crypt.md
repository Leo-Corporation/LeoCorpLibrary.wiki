## Table of content
- [Introduction](#introduction)
- [Functions](#functions)
    - [a. Encrypt](#a-encrypt)
    - [b. Decrypt](#b-decrypt)
- [Extensions](#extensions)
****

## Introduction
To use the following methods, you need to use the version 2.6 or higher of LeoCorpLibrary, and put this on top of your code file:

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~

## Functions
### a. Encrypt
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

It's in:
~~~ cs
LeoCorpLibrary.Crypt.Encrypt()
~~~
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

### b. Decrypt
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

It's in:
~~~ cs
LeoCorpLibrary.Crypt.Decrypt()
~~~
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

## Extensions
The `Encrypt()` and `Decrypt()` methods are also available as extensions of the `string` type. They can be used when you import the `LeoCorpLibrary.Extensions` namespace.

[Click here](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Extensions) to go to the Extensions page.

[Go to top](#table-of-content)