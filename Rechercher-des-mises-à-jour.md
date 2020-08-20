## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
  * [a. IsAvailable](#a-isavailable)
  * [b. Check](#b-check)
  * [c. GetLastVersion](#c-getlastversion)
  * [d. Install](#d-install)
  * [e. GetLastVersionAsync](#e-getlastversionasync)
****
## Introduction
Lors du développement d'un logiciel, vous aurez probablement besoin d'un système de mise à jour. C'est pour cela que LeoCorpLibrary comporte des fonctions à ce sujet. Le système de recherche de mises à jour va vous permettre de savoir au programme, s'il est à jour ou non.
> Attention : Toutes les fonctions liées aux systèmes de mises à jour sont toujours en cours de développement, ce qui signifie que les fonctions ne sont peut-être pas adaptées à ce que vous recherchez. Vous pouvez toujours jeter un coup d'oeil au [code source](https://github.com/Leo-Corporation/LeoCorpLibrary/blob/master/LeoCorpLibrary/Update.cs) pour le réutiliser et l'adapter à vos besoins.

Pour utiliser les dfférentes foncctions de LeoCorpLibrary, vous devez insérer cette ligne, tout en haut de la page où vous travaillez :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~

## Fonctions
**Attention :** Avant de commencer, veuillez à ce que la référence `LeoCorpLibrary` soit bien présente dans votre projet.
### a. IsAvailable
**Cette fonction est disponible dans les versions 1.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction ``IsAvailable()`` vous permet de vérifier si des mises à jour sont disponibles pour votre logiciel en retournant une valeur `bool`. Elle se situe dans :
~~~ cs
LeoCorpLibrary.Update.IsAvailable()
~~~
> Note : Vous ne pouvez pas utiliser simplement cette fonction en écrivant `Update.IsAvailable()`, car un conflit avec une autre fonction peut avoir lieu (`Control.Update()`).
A la place, utilisez `LeoCorpLibrary.Update.IsAvailable()`. 

Cette fonction a besoin des paramètres suivants dans l'ordre :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| string | version | Version actuelle du logiciel | "1.0.0.0" |
| string | lastVersion | Dernière version du logiciel | "1.1.0.0" |

Voici un exemple de l'emploi de cette fonction qui utilise la fonction [GetLastVersion](#c-getlastversion) :

C#
~~~ cs
string lastVersion = LeoCorpLibrary.Update.GetLastVersion("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt");
if (LeoCorpLibrary.Update.IsAvailable("1.0.0.0", lastVersion)) // Si MAJs disponibles
{
    MessageBox.Show("Update dispo");
}
else
{
    MessageBox.Show("Pas d'update dispo");
}
~~~
VB
~~~ vb
Dim lastVersion = LeoCorpLibrary.Update.GetLastVersion("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt")
If (LeoCorpLibrary.Update.IsAvailable("1.0.0.0", lastVersion)) Then ' Si MAJs disponibles
    MsgBox("Update dispo")
Else
    MsgBox("Update non dispo")
End If
~~~
[Retour en haut](#table-des-matières)
### b. Check
**Cette fonction est disponible dans les versions 1.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction ``Check()`` vous permet de vérifier si des mises à jour sont disponibles pour votre logiciel. Elle se situe dans :
~~~ cs
LeoCorpLibrary.Update.Check()
~~~
> Note : Vous ne pouvez pas utiliser simplement cette fonction en écrivant `Update.Check()`, car un conflit avec une autre fonction peut avoir lieu (`Control.Update()`).
A la place, utilisez `LeoCorpLibrary.Update.Check()`. 

Cette fonction a le même objectif que [la première](#a-isavailable), à l'exception qu'elle ne retourne pas de valeur ``bool``. A la place, cette fonction vous propose d'ouvrir une fenêtre si des mises à jour sont disponibles ou non.

Cette fonction a besoin des paramètres suivants dans l'ordre :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| string | version | Version actuelle du logiciel | "1.0.0.0" |
| string | lastVersion | Dernière version du logiciel | "1.1.0.0" |
| Form | availableUpdateForm | Fenêtre qui s'affiche si des mises à jour sont disponibles | Form1 |
| Form | noUpdateForm | Fenêtre qui s'affiche lorsqu'aucune mises à jour n'est disponibles | Form2 |

Voici un exemple d'utilisation qui utilise la fonction [GetLastVersion](#c-getlastversion) :

C#
~~~ cs
string lastVersion = LeoCorpLibrary.Update.GetLastVersion("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt");
LeoCorpLibrary.Update.Check("1.0.0.0", lastVersion, new MAJ_AV(), new MAJ_UN());
// Une fenêtre s'ouvrira en fonction du résultat
~~~
VB
~~~ vb
Dim LastVersion = LeoCorpLibrary.Update.GetLastVersion("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt")
LeoCorpLibrary.Update.Check("1.0.0.0", LastVersion, new MAJ_AV, new MAJ_UN)
' Une fenêtre s'ouvrira en fonction du résultat
~~~
[Retour en haut](#table-des-matières)
### c. GetLastVersion
**Cette fonction est disponible dans les versions 1.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetLastVersion()` permet d'obtenir la dernière version d'un logiciel, à partir d'un fichier texte (*.txt). Cette fonction retourne la dernière version sous forme de `string`.

Cette fonction ne prend qu'un paramètre :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| string | lastVersionFileLink | Lien du fichier où se situe le numéro de la dernière version | "[https://example.com/Version.txt](https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt)" |

> Note : Vous ne pouvez pas utiliser simplement cette fonction en écrivant `Update.GetLastVersion()`, car un conflit avec une autre fonction peut avoir lieu (`Control.Update()`).
A la place, utilisez `LeoCorpLibrary.Update.GetLastVersion()`. 


Voici un exmple d'utilisation cette fonction :

C#
~~~ cs
string lastVersion = LeoCorpLibrary.Update.GetLastVersion("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt");
// Vous pouvez utiliser la variable "lastVersion" dans la fonction 
// 'IsAvailable()'
// ou dans la fonction 'Check()'
~~~
VB
~~~ vb
Dim LastVersion = LeoCorpLibrary.Update.GetLastVersion("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt")
' Vous pouvez utiliser la variable "LastVersion" dans la fonction 
' 'IsAvailable()'
' ou dans la fonction 'Check()'
~~~
[Retour en haut](#table-des-matières)
### d. Install
**Cette fonction est disponible dans les versions 1.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `Install()` permet d'installer une mise à jour. Si vous souhaitez mettre à jour votre logiciel en utilisant cette fonction, nous vous recommandons de créer un second programme (Updater) pour utiliser cette fonction. Ce programme doit avoir les privilège d'administrateur pour pouvoir modifier le fichier. Vous pouvez activer cette fonction dans le fichier `app.manifest`. [Vous pouvez le créer dans Visual Studio](https://stackoverflow.com/questions/8141795/how-to-add-an-assembly-manifest-to-a-net-executable). Modifiez ceci :
~~~ diff
- <requestedExecutionLevel  level="asInvoker" uiAccess="false" />
+ <requestedExecutionLevel  level="requireAdministrator" uiAccess="false" />
~~~

Cette fonction a trois paramètres dont 1 facultatif :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| string | filePath| Emplacement du fichier | "C:/Programme/Program.exe" |
| string | lastVersionLink | Lien du nouveau fichier  | "[https://example.com/Program.exe](https://dl.dropboxusercontent.com/s/tlekj6j834tgi3r/GestionPersoX.exe)" |
| bool | fromAppStartupPath | (facultatif) Ouvrir le fichier depuis l'emplacement du programme| ``true`` |

Le dernier paramètre est facultatif, ce qui signifie que vous n'avez pas besoin de spécifier une valeur. Si vous spécifiez la valeur ``true``, vous devez seulement spécifier l'emplacement du fichier à partir de l'emplacement actuel. 

> Note : Vous ne pouvez pas utiliser simplement cette fonction en écrivant `Update.Install()`, car un conflit avec une autre fonction peut avoir lieu (`Control.Update()`).
A la place, utilisez `LeoCorpLibrary.Update.Install()`. 

Exemple :

C#
~~~ cs
string link = "https://dl.dropboxusercontent.com/s/tlekj6j834tgi3r/GestionPersoX.exe";

LeoCorpLibrary.Update.Install("C:/Programme/Programme.exe", link);
// Partons du principe que le programme se situe dans 'C:\Programme\", alors :

LeoCorpLibrary.Update.Install("/Programme.exe", link, true)
~~~
VB
~~~ vb
Dim link = "https://dl.dropboxusercontent.com/s/tlekj6j834tgi3r/GestionPersoX.exe"

LeoCorpLibrary.Update.Install("C:/Programme/Programme.exe", link)
' Partons du principe que le programme se situe dans 'C:\Programme\', alors :

LeoCorpLibrary.Update.Install("/Programme.exe", link, True)
~~~
[Retour en haut](#table-des-matières)
### e. GetLastVersionAsync
**Cette fonction est disponible dans les versions 2.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetLastVersionAsync()` permet d'obtenir la dernière version d'un logiciel, à partir d'un fichier texte (*.txt) de manière asynchrone. Cette fonction retourne la dernière version sous forme de `string`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Update.GetLastVersionAsync()
~~~

Cette fonction ne prend qu'un paramètre :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| string | lastVersionFileLink | Lien du fichier où se situe le numéro de la dernière version | "[https://example.com/Version.txt](https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt)" |

> Note : Vous ne pouvez pas utiliser simplement cette fonction en écrivant `Update.GetLastVersionAsync()`, car un conflit avec une autre fonction peut avoir lieu (`Control.Update()`).
A la place, utilisez `LeoCorpLibrary.Update.GetLastVersionAsync()`.

Voici un exemple d'utilisation :

C#
~~~ cs
async void GetVersion()
{
    string version = await LeoCorpLibrary.Update.GetLastVersionAsync("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt");
}
~~~
VB
~~~ vb
Private Async Sub GetVersion()
    Dim version As String = Await LeoCorpLibrary.Update.GetLastVersionAsync("https://dl.dropboxusercontent.com/s/j3fn78x3lcmowpr/Version.txt")
End Sub
~~~
[Retour en haut](#table-des-matières)