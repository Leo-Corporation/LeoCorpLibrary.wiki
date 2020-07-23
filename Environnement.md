## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
- [Env](#env)
  - [a. GetFilesCount](#a-getfilescount)
  - [b. GetDirectoriesCount](#b-getdirectoriescount)
  - [c. GetTotalDriveSpace](#c-gettotaldrivespace)
  - [d. GetDriveAvailableFreeSpace](#d-getdriveavailablefreespace)
  - [e. GetOccupiedDriveSpace](#e-getoccupieddrivespace)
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