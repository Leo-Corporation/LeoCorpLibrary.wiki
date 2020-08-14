## Table des matières
- [Introduction](#introduction)
- [Fonction](#fonction)
****
## Introduction
Pour générer un mot de passe en utilisant LeoCorpLib, vous devez obligatoirement avoir ajouté la référence dans votre projet. N'oubliez pas d'inclure tout en haut du fichier où vous travaillez ceci :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
## Fonction
**Cette fonction est disponible dans les versions 1.4 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core | ✔ Compatible |
</details>

Pour générer un mot de passe, vous devez appeler la fonction ``Generate()`` (string) située dans :
``` cs
LeoCorpLibrary.Password.Generate()
```
> Note : Si vous avez inséré dans votre code la ligne présente dans l'introduction, vous n'avez pas besoin de mettre "LeoCorpLibrary"

Cette fonction dispose de paramètres **obligatoires** pour fonctionner correctement. Les voici dans l'ordre :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| int | lenght | Longueur du mot de passe | 10
| string | chars | Caractères utilisés pour générer un mot de passe | "a,b,c,d"
| string | separator | Séparateur | ","

Voici un exemple d'utilisation de cette fonction :

C#
~~~ cs
Console.WriteLine(Password.Generate(10, "a,b,c,d", ","));
~~~
VB
~~~ vb
Console.WriteLine(Password.Generate(10, "a,b,c,d", ","))
~~~
[Retour en haut](#table-des-matières)