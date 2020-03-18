## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
  * [a. IsAvailable()](#a-isavailable)
  * [b. IsAvailableTestSite](#b-isavailabletestsite)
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
### a. IsAvailable()
Cette fonction va essayer d'ouvrir la page https://bing.com. Si la fonction y arrive, c'est qu'une connexion à internet est disponible (retourne `true`) Dans le cas contraire, la fonction retourne ``false``.

Exemple d'utilisation :

C#
~~~ cs
bool networkConnection = new NetworkConnection().IsAvailable();
if (networkConnection) { // Si true
    Console.WriteLine("Internet est disponible");
}else{
    Console.WriteLine("Internet n'est pas disponible");
}
~~~
VB
~~~ vb
Dim networkConnection As Boolean = New NetworkConnection().IsAvailable()
If (networkConnection) Then ' Si true
    Console.WriteLine("Internet est disponible")
Else
    Console.WriteLine("Internet n'est pas disponible")
End If
~~~
### b. IsAvailableTestSite()
Cette fonction va essayer d'ouvrir une page que vous avez spécifié. Si la fonction y arrive, c'est qu'une connexion à internet est disponible (retourne `true`) Dans le cas contraire, la fonction retourne ``false``.

Pour que cette fonction fonctionne, vous devez spécifier une URL valide d'un site internet.

Exemple :

`IsAvailableTestSite("https://example.com")`

Exemple d'utilisation :

C#
~~~ cs
bool networkConnection = new NetworkConnection().IsAvailableTestSite("https://example.com");
if (networkConnection) { // Si true
    Console.WriteLine("Internet est disponible");
}else{
    Console.WriteLine("Internet n'est pas disponible");
}
~~~
VB
~~~ vb
Dim networkConnection As Boolean = New NetworkConnection().IsAvailableTestSite("https://example.com")
If (networkConnection) Then ' Si true
    Console.WriteLine("Internet est disponible")
Else
    Console.WriteLine("Internet n'est pas disponible")
End If
~~~
[Retour en haut](#table-des-matières)