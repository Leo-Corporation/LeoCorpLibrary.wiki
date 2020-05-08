## Table des matières
- [1. Ajouter la bibliothèque dans un projet](#1-ajouter-la-bibliothèque-dans-un-projet)
- [2. Utiliser le code](#2-utiliser-le-code)
****
## 1. Ajouter la bibliothèque dans un projet
Si vous souhaiter ajouter la bibliothèque dans un projet, suivez ces étapes :

1. Dans l'explorateur de solutions, faites un clic droit sur le projet auquel vous voulez ajouter la bibliothèque.

2. Cliquez dans le menu sur "Gérer les packages NuGet"

![Package Nuget](https://raw.githubusercontent.com/Leo-Corporation/LeoCorp-Docs/master/Documentation/Images/LeoCorpLibrary/Annotation%202020-05-08%20135109.png)


3. Une nouvelle page s'est ouverte, assurez-vous de bien être dans l'onglet "Parcourir". Recherchez "LeoCorpLibrary" et sélectionnez le résultat "LeoCorpLibrary" (généralement le premier)

![Rechercher le package NuGet](https://raw.githubusercontent.com/Leo-Corporation/LeoCorp-Docs/master/Documentation/Images/LeoCorpLibrary/Annotation%202020-05-08%20135455.png)

4. Sur la droite, un panneau s'est ouvert : Il affiche les informations sur le package. Vous pouvez cliquez sur le bouton "Installer"

![Installer](https://raw.githubusercontent.com/Leo-Corporation/LeoCorp-Docs/master/Documentation/Images/LeoCorpLibrary/Annotation%202020-05-08%20135606.png)

5. Une nouvelle fenêtre s'est ouverte : Cliquez sur le bouton "OK". Le package va être installé dans votre projet.

![OK](https://raw.githubusercontent.com/Leo-Corporation/LeoCorp-Docs/master/Documentation/Images/LeoCorpLibrary/Annotation%202020-05-08%20135839.png)

La référence `LeoCorpLibrary` a été ajoutée au projet. Pour vérifier si c'est bien le cas, allez dans l"explorateur de solutions, "déroulez" votre projet. Déroulez "Références", normalement, en dessous de "Références", se situe un élément nommé `LeoCorpLibrary`.

## 2. Utiliser le code
Pour pouvoir appeler des fonctions, méthodes et/ou classes, vous devez insérer ce code tout en haut de votre fichier :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
> Note : dans les versions les plus récentes de Visual Studio 2019, IntelliSense importe automatiquement la référence à votre code si vous tapez le nom d'une classe ou d'un espace de nom appartenant à la bibliothèque.