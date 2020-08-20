## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
- [Env](#env)
  - [a. GetFilesCount](#a-getfilescount)
  - [b. GetDirectoriesCount](#b-getdirectoriescount)
  - [c. GetTotalDriveSpace](#c-gettotaldrivespace)
  - [d. GetDriveAvailableFreeSpace](#d-getdriveavailablefreespace)
  - [e. GetOccupiedDriveSpace](#e-getoccupieddrivespace)
  - [f. GetWindowsVersion](#f-getwindowsversion)
  - [g. ExecuteAsAdmin](#g-executeasadmin)
  - [h. CountFileCharacters](#h-countfilecharacters)
  - [i. CountFileCharactersAsync](#i-countfilecharactersasync)
  - [j. GetUnixTime](#j-getunixtime)
****
## Introduction
Pour pouvoir utiliser les diverses fonctionnalités permettant de convertir des types de couleurs, vous devez utiliser la version 1.6.x (ou ulterieure) de LeoCorpLibrary et ajouter ceci en haut de votre fichier de code :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
## Fonctions
Il existe de plusieurs fonctions dans la partie "Environnement" de LeoCorpLibrary. Ces fonctions permettent d'obtenir des informations sur l'envrionnement de l'utilisateur, comme par exemple l'espace de stockage disponible sur un lecteur.
## Env
### a. GetFilesCount
**Cette fonction est disponible dans les versions 1.6 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetFilesCount()` vous permet d'obtenir le nombre de fichiers présents dans un répertoire spécifié. Elle retourne une valeur `int` et possède deux variantes :

**Variante 1**
~~~ cs
Env.GetFilesCount(string directory) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | directory | Répertoire où compter le nombre de fichiers |

**Variante 2**
~~~ cs
Env.GetFilesCount(string directory, bool includeSubDirectories) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | directory | Répertoire où compter le nombre de fichiers |
| bool | includeSubDirectories | Compter aussi les fichiers se situant dans les sous répertoires |

Voici un exemple d'utilisation :

C#
~~~ cs
// Sans les sous-répertoires
int fileNumber = Env.GetFilesCount(@"C:\Users");

// Avec les sous-répertoires
int fileNumberWithSubDirectories = Env.GetFilesCount(@"C:\Users", true);
~~~
VB
~~~ vb
' Sans les sous-répertoires
Dim fileNumber As Integer = Env.GetFilesCount("C:/Users")

' Avec les sous-répertoires
Dim fileNumberWithSubDirectories As Integer = Env.GetFilesCount("C:/Users", True)
~~~
[Retour en haut](#table-des-matières)
### b. GetDirectoriesCount
**Cette fonction est disponible dans les versions 1.6 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetDirectoriesCount()` vous permet d'obtenir le nombre de répertoires présents dans un répertoire spécifié. Elle retourne une valeur `int` et possède deux variantes :

**Variante 1**
~~~ cs
Env.GetDirectoriesCount(string directory) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | directory | Répertoire où compter le nombre de répertoires |

**Variante 2**
~~~ cs
Env.GetDirectoriesCount(string directory, bool includeSubDirectories) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | directory | Répertoire où compter le nombre de répertoires |
| bool | includeSubDirectories | Compter aussi les répertoires se situant dans les sous répertoires |

Voici un exemple d'utilisation :

C#
~~~ cs
// Sans les sous-répertoires
int directoryNumber = Env.GetDirectoriesCount(@"C:\Users");

// Avec les sous-répertoires
int directoryNumberWithSubDirectories = Env.GetDirectoriesCount(@"C:\Users", true);
~~~
VB
~~~ vb
' Sans les sous-répertoires
Dim directoryNumber As Integer = Env.GetDirectoriesCount("C:/Users")

' Avec les sous-répertoires
Dim directoryNumberWithSubDirectories As Integer = Env.GetDirectoriesCount("C:/Users", True)
~~~
[Retour en haut](#table-des-matières)
### c. GetTotalDriveSpace
**Cette fonction est disponible dans les versions 1.6 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetTotalDriveSpace()` vous permet d'obtenir l'espace total d'un lecteur/disque dur. Elle retourne une valeur `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.GetTotalDriveSpace()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| string | drive | Répertoire du lecteur | C:\ |
| UnitType | unitType | Type d'unite à retourner (MB, GB) | UnitType.Gigabyte|

Voici un exemple d'utilisation :

C#
~~~ cs
double totalSpace = Env.GetTotalDriveSpace(@"C:\", UnitType.Gigabyte);
~~~
VB
~~~ vb
Dim totalSpace As Double = Env.GetTotalDriveSpace("C:/", UnitType.Gigabyte)
~~~
[Retour en haut](#table-des-matières)
### d. GetDriveAvailableFreeSpace
**Cette fonction est disponible dans les versions 1.6 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetDriveAvailableFreeSpace()` vous permet d'obtenir l'espace disponible sur un lecteur/disque dur. Elle retourne une valeur `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.GetDriveAvailableFreeSpace()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| string | drive | Répertoire du lecteur | C:\ |
| UnitType | unitType | Type d'unite à retourner (MB, GB) | UnitType.Gigabyte|

Voici un exemple d'utilisation :

C#
~~~ cs
double freeSpace = Env.GetDriveAvailableFreeSpace(@"C:\", UnitType.Gigabyte);
~~~
VB
~~~ vb
Dim freeSpace As Double = Env.GetDriveAvailableFreeSpace("C:/", UnitType.Gigabyte)
~~~
[Retour en haut](#table-des-matières)
### e. GetOccupiedDriveSpace
**Cette fonction est disponible dans les versions 1.6 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetOccupiedDriveSpace()` vous permet d'obtenir l'espace occupé sur un lecteur/disque dur. Elle retourne une valeur `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.GetOccupiedDriveSpace()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| string | drive | Répertoire du lecteur | C:\ |
| UnitType | unitType | Type d'unite à retourner (MB, GB) | UnitType.Gigabyte|

Voici un exemple d'utilisation :

C#
~~~ cs
double occupiedSpace = GetOccupiedDriveSpace(@"C:\", UnitType.Gigabyte);
~~~
VB
~~~ vb
Dim occupiedSpace As Double = GetOccupiedDriveSpace("C:/", UnitType.Gigabyte)
~~~
[Retour en haut](#table-des-matières)
### f. GetWindowsVersion
**Cette fonction est disponible dans les versions 1.9 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetWindowsVersion()` vous permet d'obtenir la version de Windows que vous exécutez. Elle retourne une valeur `WindowsVersion`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.GetWindowsVersion()
~~~
**Attention : Pour que cette méthode puisse fonctionner correctement, vous devez impérativement avoir un fichier app.manifest présent dans votre projet, avec :**
~~~ xml
<compatibility xmlns="urn:schemas-microsoft-com:compatibility.v1">
    <application>
      <!-- Liste des versions de Windows pour lesquelles cette application a été testée,
           et sur lesquelles elle doit fonctionner. Décommentez éléments appropriés,
           et Windows va automatiquement sélectionner l'environnement le plus compatible. -->

      <!-- Windows Vista -->
      <!--<supportedOS Id="{e2011457-1546-43c5-a5fe-008deee3d3f0}" />-->

      <!-- Windows 7 -->
      <supportedOS Id="{35138b9a-5d96-4fbd-8e2d-a2440225f93a}" />

      <!-- Windows 8 -->
      <supportedOS Id="{4a2f28e3-53b9-4441-ba9c-d69d4a4a6e38}" />

      <!-- Windows 8.1 -->
      <supportedOS Id="{1f676c76-80e1-4239-95bb-83d0f6d0da78}" />

      <!-- Windows 10 -->
      <supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}" />

    </application>
  </compatibility>
~~~
> Ce fichier est un exemple. Vous pouvez créer ce fichier en faisant un clic droit sur le projet, puis "Ajouter", "Nouvel élément", puis "Fichier manifeste" et enfin "Ajouter".

Si vous ne mettez pas ces informations, et que vous exécutez Windows 10, ou Windows 8.1, la fonction va retourner `WindowsVersion.Windows8`.

Voici un exemple d'utilisation :

C#
~~~ cs
WindowsVersion winver = Env.GetWindowsVersion(); // Obtenir la version
/*
Peut retourner :
WindowsVersion.Windows7
WindowsVersion.Windows8
WindowsVersion.Windows81
WindowsVersion.Windows10
/*
~~~
VB
~~~ vb
Dim winver As WindowsVersion = Env.GetWindowsVersion() ' Obtenir la version
' Peut retourner :
' WindowsVersion.Windows7
' WindowsVersion.Windows8
' WindowsVersion.Windows81
' WindowsVersion.Windows10
~~~
[Retour en haut](#table-des-matières)
### g. ExecuteAsAdmin
**Cette fonction est disponible dans les versions 1.9 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `ExecuteAsAdmin()` permet d'exécuter un programme en mode administrateur sous Windows.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.ExecuteAsAdmin()
~~~
Cette fonction possède deux variantes :

**Variante 1**
~~~ cs
Env.ExecuteAsAdmin(Process process) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| Process | process | Processus avec `StartInfo.FileName` indiqué |

**Variante 2**
~~~ cs
Env.ExecuteAsAdmin(string filename) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | filename | Emplacement où lancer le programme en mode administrateur |

Voici un exemple d'utilisation :

C#
~~~ cs
// Variante 1
Process process = new Process();
process.StartInfo.FileName = @"C:\Windows\System32\cmd.exe";
Env.ExecuteAsAdmin(process);

// Variante 2
Env.ExecuteAsAdmin(@"C:\Windows\System32\cmd.exe");
~~~
VB
~~~ vb
' Variante 1
Dim process As Process = New Process()
process.StartInfo.FileName = "C:/Windows/System32/cmd.exe"
Env.ExecuteAsAdmin(process)

' Variante 2
Env.ExecuteAsAdmin("C:/Windows/System32/cmd.exe")
~~~
[Retour en haut](#table-des-matières)
### h. CountFileCharacters
**Cette fonction est disponible dans les versions 2.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `CountFileCharacters()` permet de compter le nombre de caractères présents dans un fichier spécifique. Elle retourne une valeur de type ``int``.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.CountFileCharacters()
~~~

Elle possède deux arguments :
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | fileName | Emplacement du fichier où compter le nombre de caractères |

Voici un exemple d'utilisation :

C#
~~~ cs
string filePath = @"C:\File.txt";
int characters = Env.CountFileCharacters(filePath);
~~~
VB
~~~ vb
Dim filePath As String = "C:\\File.txt"
Dim characters As Integer = Env.CountFileCharacyers(filePath)
~~~
[Retour en haut](#table-des-matières)
### i. CountFileCharactersAsync
**Cette fonction est disponible dans les versions 2.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `CountFileCharactersAsync()` permet de compter le nombre de caractères présents dans un fichier spécifique, de manière asynchrone. Elle retourne une valeur de type `Task<int>`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.CountFileCharactersAsync()
~~~

Elle possède un argument :
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| string | fileName | Emplacement du fichier où compter le nombre de caractères |

Voici un exemple d'utilisation :

C#
~~~ cs
async void CountCharacters()
{
  string filePath = @"C:\File.txt";
  int count = await Env.CountFileCharactersAsync(filePath);
}
~~~
VB
~~~ vb
Private Async Sub CountCharacters()
    Dim filePath As String = "C:\\File.txt"
    Dim count As Integer = Await Env.CountFileCharactersAsync(filePath)
End Sub
~~~
[Retour en haut](#table-des-matières)
### j. GetUnixTime
**Cette fonction est disponible dans les versions 2.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction vous permet d'obtenir l'UnixTime actuel ou l'UnixTime d'une spécifique. Elle retourne une valeur de type `int`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Env.GetUnixTime()
~~~

Elle possède deux variantes :

**Variante 1**

Cette première variante ne possède pas d'arguments, et retourne l'UnixTime actuel.

**Variante 2**

Cette variante possède un argument :

| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| DateTime | date | Date où il faut obtenir l'Unix Time |

Voici un exemple d'utilisation :

C#
~~~ cs
// Variante 1
int curentUnixTime = Env.GetUnixTime();

// Variante 2
DateTime dateTime = new DateTime(1970, 1, 1);
int unixTime = Env.GetUnixTime(dateTime);
~~~
VB
~~~ vb
' Variante 1
Dim curentUnixTime As Integer = Env.GetUnixTime()

' Variante 2
Dim dateTime As DateTime = New DateTime(1970, 1, 1)
Dim unixTime As Integer = Env.GetUnixTime(dateTime)
~~~
[Retour en haut](#table-des-matières)