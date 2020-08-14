## Tables des matières
- [Introduction](#introduction)
  - [a. Configuration requise](#a-configuration-requise)
  - [b. Fonctionnement](#b-fonctionnement)
- [Fonctions](#fonctions)
  - [a. ListViewContent](#a-listviewcontent)
****
## Introduction
### a. Configuration requise
Pour pouvoir utiliser les fonctions présentes, vous devez utiliser la version 1.7 de LeoCorpLibrary ou une versions ultérieure et ajouter ceci en haut de votre fichier de code :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
### b. Fonctionnement
Pour comprendre le fonctionnement, lisez [système de sauvegarde](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Sauvegarder-dans-un-fichier).

1. Le système va commencer par lire le fichier.
2. Le système va séparer les éléments.
3. Le système va séparer les colonnes
4. A partir des données, il va créer un `ListViewItem`.
5. Il charge le ListViewItem dans la ListView spécifiée.
## Fonctions
### a. ListViewContent
**Cette fonction est disponible dans les versions 1.7 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `ListViewContent()` vous permet de charger à partir d'un fichier de sauvegarde, le contenu d'une `ListView`.
Nous recommandons les paramètres suivants pour votre ListView :

- Mode de vue ``Details``
- ``FullRowSelect`` = true

Il existe plusieurs variantes de cette fonction :

**Variante 1**
~~~ cs
LeoCorpLibrary.Load.ListViewContent(ListView listView1, string filePath) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | ListView dont il faut charger le contenu |
| string | filePath | Emplacement où se situe le contenu |

**Variante 2**
~~~ cs
LeoCorpLibrary.Load.ListViewContent(ListView listView1, string filePath, string itemSplit, string columnSplit) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | ListView dont il faut sauvegarder le contenu |
| string | filePath | Emplacement où sauvegarder le contenu |
| string | itemSplit | Séparateur d'éléments |
| string | columnSplit | Séparateur de colonnes |

Voici un exemple d'utilisation :

C#
~~~ cs
// Variante 1
LeoCorpLibrary.Load.ListViewContent(listView1, @"C:\content.txt");

// Variante 2
LeoCorpLibrary.Load.ListViewContent(listView1, @"C:\content.txt", "/*E*/", "/*C*/");
~~~
VB
~~~ vb
' Variante 1
LeoCorpLibrary.Load.ListViewContent(ListView1, "C:/content.txt")

' Variante 2
LeoCorpLibrary.Load.ListViewContent(ListVew1, "C:/content.txt", "/*E*/", "/*C*/")
~~~
> Note : Dans les exemples, vous avez remarqué qu'au lieu de mettre simple `Load.ListViewContent`, il y a `LeoCorpLibrary.Load.ListViewContent`. C'est à cause d'un conflit avec `Load` qui est un évènement dans Windows Forms.

[Retour en haut](#table-des-matières)