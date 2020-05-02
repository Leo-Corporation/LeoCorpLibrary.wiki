## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
- [Maths](#maths)
  - [a. Sum](#a-sum)
  - [b. GetBiggestNumber](#b-getbiggestnumber)
  - [c. GetLowestNumber](#c-getlowestnumber)
- [Circle](#circle)
  - [a. GetArea](#a-getarea)
  - [b. GetPerimeter](#b-getperimeter)
- [Triangle](#triangle)
  - [a. GetArea](#a-getarea-1)
  - [b. GetPerimeter](#b-getperimeter-1)
  - [c. IsBuildable](#c-isbuildable)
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

> Note : Vous pouvez également spécifier des nombres négatifs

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
### b. GetBiggestNumber
La fonction `GetBiggestNumber()` permet d'obtenir à partir d'une liste de nombre de type `double`, le plus grand d'entre eux. Elle retourne également une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.GetBiggestNumber()
~~~
Vous devez spécifier en tant qu'argument, les nombres dont vous voulez obtenir le plus grans d'entre-eux.

> Note : Vous pouvez également spécifier des nombres négatifs

Voici un exemple d'utilisation :

C#
~~~ cs
double biggestNumber = new Maths().GetBiggestNumber(0, 2, 3, 4, 5, 9, 8, 1);
~~~
VB
~~~ vb
Dim biggestNumber As Double = New Maths().GetBiggestNumber(0, 2, 3, 4, 5, 9, 8, 1)
~~~
[Retour en haut](#table-des-matières)
### c. GetLowestNumber
La fonction `GetLowestNumber()` permet d'obtneir à partir d'une liste de nombre de type `double`, le plus petit d'entre eux. Elle retourne également une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.GetLowestNumber()
~~~
Vous devez spécifier en tant qu'argument, les nombres dont vous voulez obtenir le plus grans d'entre-eux.

> Note : Vous pouvez également spécifier des nombres négatifs

Voici un exmple d'utilisation :

C#
~~~ cs
double lowestNumber = new Maths().GetLowestNumber(0, 2, -1, 2.32);
~~~
VB
~~~ vb
Dim lowestNumber As Double = New Maths().GetLowestNumber(0, 2, -1, 2.32)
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
La fonction `GetArea()` permet d'obtenir l'aire d'un triangle à partir de la hauteur et de la base de ce dernier. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Triangle.GetArea()
~~~
Cette fonction possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | height | Hauteur du triangle | 5.48 |
| double | weight | Largeur/base du triangle | 4.12 |

Voici un exmple d'utilisation :

C#
~~~ cs
double triangleArea = new Maths.Triangle().GetArea(5.48, 4.12);
~~~
VB
~~~ vb
Dim triangleArea As Double = New Maths.Triangle().GetArea(5.48, 4.12)
~~~
[Retour en haut](#table-des-matières)
### b. GetPerimeter
La fonction `GetPerimeter()` permet d'obtenir le prérimètre d'un triangle, à partir de la longueur de ses côtés. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Triangle.GetPerimeter()
~~~
Cette fonction possède trois arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | side1 | Côté du triangle | 5.48 |
| double | side2 | Côté du triangle | 4.12 |
| double | side3 | Côté du triangle | 6 |

Voici un exmple d'utilisation :

C#
~~~ cs
double trianglePerimeter = new Maths.Triangle().GetPerimeter(5.48, 4.12, 6);
~~~
VB
~~~ vb
Dim trianglePerimeter As Double = New Maths.Triangle().GetPerimeter(5.48, 4.12, 6)
~~~
[Retour en haut](#table-des-matières)
### c. IsBuildable
La fonction `IsBuildable()` permet de connaître si un triangle est construisable ou non à partir des dimentions de ce triangle. Elle retourne une valeur de type `bool`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Triangle.IsBuildable()
~~~
Cete fonction possède tois arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | side1 | Côté du triangle | 4.5 |
| double | side2 | Côté du triangle | 9.1 |
| double | side3 | Côté du triangle | 12.45 |

Voici un exemple d'utilisation :

C#
~~~ cs
bool isBuildable = new Maths.Triangle().IsBuildable(4.5, 9.1, 12.45);
~~~
VB
~~~ vb
Dim isBuildable As Bool = New Maths.Triangle().IsBuildable(4.5, 9.1, 12.45)
~~~
[Retour en haut](#table-des-matières)