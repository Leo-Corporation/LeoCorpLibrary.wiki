## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
- [Maths](#maths)
  - [a. Sum](#a-sum)
- [Circle](#circle)
  - [a. GetArea](#a-getarea)
  - [b. GetPerimeter](#b-getperimeter)
- [Triangle](#triangle)
  - [a. GetArea](#a-getarea)
****
## Introduction
Pour pouvoir utiliser les diverses fonctions mathématiques (calcul de l'air d'un cercle, etc...) de LeoCorpLibrary, vous devez avoir importé la bibliothèque dans votre projet (soit le ``.dll``, soit le package NuGet)
Vous devez avoir au moins la version **1.3.0.2005**.

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
## Fonctions
Il existe plusieurs fonctions dans la partie "Mathématiques" de LéoCorpLibrary.
## Maths
### a. Sum
La fonction `Sum()`, comme son nom l'indique, permet de faire une somme de nombres de type `double`.
Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Sum()
~~~
Vous devez sépcifier en tant qu'argument les nombres dont vous voulez obtenir la somme, en séparant ces derniers par une virgule.

Voici un exemple d'utilisation :

C#
~~~ cs
double numberSum = new Maths().Sum(0, 2, 5, 6, 4);
~~~
VB
~~~ vb
Dim numberSum As Double = New Math().Sum(0, 2, 5, 6, 4)
~~~
[Retour en haut](#table-des-matières)
## Circle
### a. GetArea
La fonction `GetArea()` permet d'obtenir l'aire d'un cercle à partir d'un rayon donné. Elle retourne une valeur de type `double`.
Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Circle.GetArea()
~~~
Cette fonction possède un seul argument :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cercle | 15.12 |

Voici un exmple d'utilisation :

C#
~~~ cs
double circleArea = new Maths.Circle().GetCircleArea(12.458);
~~~
VB
~~~ vb
Dim circleArea As Double = New Maths.Circle().GetCircleArea(12.458)
~~~
[Retour en haut](#table-des-matières)
### b. GetPerimeter
La fonction `GetPerimeter()` permet d'obtenir le périmètre d'un cercle à partir d'un rayon donné. Elle retourne une valeur de type `double`.
Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Circle.GetPerimeter()
~~~
Cette fonction possède un seul argument :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cercle | 14.1 |

Voici un exmple d'utilisation :

C#
~~~ cs
double circlePerimeter = new Maths.Circle().GetPerimeter(11.2);
~~~
VB
~~~ vb
Dim circlePerimeter As Double = New Maths.Circle().GetPerimeter(11.2)
~~~
[Retour en haut](#table-des-matières)
## Triangle
### a. GetArea
La documentation arrive prochainement