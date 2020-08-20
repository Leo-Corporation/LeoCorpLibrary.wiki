## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
  * [a. IsAvailable](#a-isavailable)
  * [b. IsAvailableTestSite](#b-isavailabletestsite)
  * [c. IsAvailableAsync](#c-isavailableasync)
  * [d. IsAvailableTestSiteAsync](#d-isavailabletestsiteasync)
****
## Introduction
Pour vérifier si une connexion internet est disponible en utilisant LeoCorpLib, vous devez obligatoirement avoir ajouté la référence dans votre projet. N'oubliez pas d'inclure tout en haut du fichier où vous travaillez ceci :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
## Fonctions
Il existe actuellement deux méthodes de type **`bool`** pour vérifier si une connexion internet est disponible ou non :
1. IsAvailable()
2. IsAvailableTestSite()
Elles se situent dans :
~~~ cs
LeoCorpLibrary.NetworkConnection.IsAvailable()
~~~
> Note : Si vous avez inséré dans votre code la ligne présente dans l'introduction, vous n'avez pas besoin de mettre "LeoCorpLibrary"
### a. IsAvailable
**Cette fonction est disponible dans les versions 1.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction va essayer d'ouvrir la page https://bing.com. Si la fonction y arrive, c'est qu'une connexion à internet est disponible (retourne `true`) Dans le cas contraire, la fonction retourne ``false``.

Exemple d'utilisation :

C#
~~~ cs
if (NetworkConnection.IsAvailable()) { // Si true
    Console.WriteLine("Internet est disponible");
}else{
    Console.WriteLine("Internet n'est pas disponible");
}
~~~
VB
~~~ vb
If (NetworkConnection.IsAvailable()) Then ' Si true
    Console.WriteLine("Internet est disponible")
Else
    Console.WriteLine("Internet n'est pas disponible")
End If
~~~
### b. IsAvailableTestSite
**Cette fonction est disponible dans les versions 1.1 et +.**
<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction va essayer d'ouvrir une page que vous avez spécifié. Si la fonction y arrive, c'est qu'une connexion à internet est disponible (retourne `true`) Dans le cas contraire, la fonction retourne ``false``.

Pour que cette fonction fonctionne, vous devez spécifier une URL valide d'un site internet.

Exemple :

`IsAvailableTestSite("https://example.com")`

Exemple d'utilisation :

C#
~~~ cs
if (NetworkConnection.IsAvailableTestSite("https://example.com")) { // Si true
    Console.WriteLine("Internet est disponible");
}else{
    Console.WriteLine("Internet n'est pas disponible");
}
~~~
VB
~~~ vb
If (NetworkConnection.IsAvailableTestSite("https://example.com")) Then ' Si true
    Console.WriteLine("Internet est disponible")
Else
    Console.WriteLine("Internet n'est pas disponible")
End If
~~~
[Retour en haut](#table-des-matières)
### c. IsAvailableAsync
**Cette fonction est disponible dans les versions 2.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de vérifier si une connexion à Internet est disponible à partir d'une requête effectuée sur un site internet (https://bing.com), de manière asynchrone. Elle retourne une valeur de type ``bool``.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.NetworkConnection.IsAvailableAsync()
~~~
Voici un exemple d'utilisation :

C#
~~~ cs
async void TestConnection()
{
    bool connectionAvailable = await NetworkConnection.IsAvailableAsync();
}
~~~
VB
~~~ vb
Private Async Sub TestConnection()
    Dim connectionAvailable As Boolean = Await NetworkConnection.IsAvailableAsync()
End Sub
~~~
[Retour en haut](#table-des-matières)
### d. IsAvailableTestSiteAsync
**Cette fonction est disponible dans les versions 2.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de vérifier si une connexion à Internet est disponible ne ffectuant une requête sur un site spécifique. Elle retourne une valeur de type ``bool``.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.NetworkConnection.IsAvailableTestSiteAsync()
~~~
Elle possède un argument :
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | site | URL du site sur lequel la connexion doit être testée |

Voici un exemple d'utilidation :

C#
~~~ cs
async void TestConnection()
{
    bool connectionAvailable = await NetworkConnection.IsAvaialableTestSiteAsync("https://leocorp.fr");
}
~~~
VB
~~~ vb
Private Async Sub TestConnection()
    Dim connectionAvailable As Boolean = Await NetworkConnection.IsAvailableTestSiteAsync("https://leocorp.fr")
End Sub
~~~
[Retour en haut](#table-des-matières)