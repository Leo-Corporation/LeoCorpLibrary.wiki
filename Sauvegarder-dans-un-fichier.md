## Table des matières
- [Introduction](#introduction)
  - [a. Configuration requise](#a-configuration-requise)
  - [b. Système de sauvegarde](#b-système-de-sauvegarde)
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
### b. Système de sauvegarde
Voici comment fonctionne le système de sauvegarde personnalisé du contenu d'une ``ListView`` : 

1. Le système va séparer les éléments avec un séparateur qui est par défaut `(*E*)`.
2. Le système va spéarer les colonnes des éléments avec un séparateur qui est par défaut `(*C*)`.
3. Le système enregistre les données dans un fichier spécifié.

Voici un exemple de fichier :
~~~
Test1(*C*)Test2(*C*)Test3(*E*)Test4(*C*)Test5(*C*)Test6(*E*)Test7(*C*)Test7(*C*)Test8(*E*)
~~~
> Note : Vous pouvez enregistrer le fichier au format que vous voulez, si vous souhaitez utiliser un format traditionnel, comme le .txt ou un format personnalisé, le système fonctionnera.
## Fonctions
### a. ListViewContent
**Cette fonction est disponible dans les versions 1.7 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core | ⚠ Partiellement compatible |
</details>

La fonction `ListViewContent()` vous permet de sauvegarder dans un fichier spécifié le contenu d'une `ListView`. Nous recommandons les paramètres suivants pour votre ListView :

- Mode de vue ``Details``
- ``FullRowSelect`` = true

Il existe plusieurs variantes de cette fonction :

**Variante 1**
~~~ cs
Save.ListViewContent(ListView listview, string filePath) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| ListView | listView | ListView dont il faut sauvegarder le contenu |
| string | filePath | Emplacement où sauvegarder le contenu |

**Variante 2**
~~~ cs
Save.ListViewContent(ListView listView, string filePath, string itemSplit, string columnSplit) {...}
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
Save.ListViewContent(listView1, @"C:\content.txt");

// Variante 2
Save.ListViewContent(listView1, @"C:\content.txt", "/*E*/", "/*C*/");
~~~
VB
~~~ vb
' Variante 1
Save.ListViewContent(ListView1, "C:/content.txt")

' Variante 2
Save.ListViewContent(ListVew1, "C:/content.txt", "/*E*/", "/*C*/")
~~~
[Retour en haut](#table-des-matières)