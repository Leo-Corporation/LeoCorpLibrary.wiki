## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
- [Maths](#maths)
  - [a. Sum](#a-sum)
  - [b. GetBiggestNumber](#b-getbiggestnumber)
  - [c. GetLowestNumber](#c-getlowestnumber)
<details>
<summary>Fonctions Géométrique</summary>

- [Circle](#circle)
  - [a. GetArea](#a-getarea)
  - [b. GetPerimeter](#b-getperimeter)
- [Cube](#cube)
  - [a. GetVolume](#a-getvolume)
  - [b. GetEdge](#b-getedge)
- [Cylinder](#cylinder)
  - [a. GetVolume](#a-getvolume-1)
  - [b. GetHeight](#b-getheight)
  - [c. GetBaseArea](#c-getbasearea)
- [Pyramid](#pyramid)
  - [a. GetVolume](#a-getvolume-2)
  - [b. GetHeight](#b-getheight-1)
  - [c. GetLengthBase](#c-getlenghtbase)
  - [d. GetWidthBase](#d-getwidthbase)
- [Triangle](#triangle)
  - [a. GetArea](#a-getarea-1)
  - [b. GetPerimeter](#b-getperimeter-1)
  - [c. IsBuildable](#c-isbuildable)
</details>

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
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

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
double numberSum = Maths.Sum(0, 2, 5, 6, 4);
~~~
VB
~~~ vb
Dim numberSum As Double = Maths.Sum(0, 2, 5, 6, 4)
~~~
[Retour en haut](#table-des-matières)
### b. GetBiggestNumber
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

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
double biggestNumber = Maths.GetBiggestNumber(0, 2, 3, 4, 5, 9, 8, 1);
~~~
VB
~~~ vb
Dim biggestNumber As Double = Maths.GetBiggestNumber(0, 2, 3, 4, 5, 9, 8, 1)
~~~
[Retour en haut](#table-des-matières)
### c. GetLowestNumber
**Cette fonction est disponible dans les versions 1.3.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetLowestNumber()` permet d'obtneir à partir d'une liste de nombre de type `double`, le plus petit d'entre eux. Elle retourne également une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.GetLowestNumber()
~~~
Vous devez spécifier en tant qu'argument, les nombres dont vous voulez obtenir le plus grans d'entre-eux.

> Note : Vous pouvez également spécifier des nombres négatifs

Voici un exemple d'utilisation :

C#
~~~ cs
double lowestNumber = Maths.GetLowestNumber(0, 2, -1, 2.32);
~~~
VB
~~~ vb
Dim lowestNumber As Double = Maths.GetLowestNumber(0, 2, -1, 2.32)
~~~
[Retour en haut](#table-des-matières)
## Circle
### a. GetArea
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetArea()` permet d'obtenir l'aire d'un cercle à partir d'un rayon donné. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Circle.GetArea()
~~~
Cette fonction possède un seul argument :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cercle | 15.12 |

Voici un exemple d'utilisation :

C#
~~~ cs
double circleArea = Maths.Circle.GetCircleArea(12.458);
~~~
VB
~~~ vb
Dim circleArea As Double = Maths.Circle.GetCircleArea(12.458)
~~~
[Retour en haut](#table-des-matières)
### b. GetPerimeter
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetPerimeter()` permet d'obtenir le périmètre d'un cercle à partir d'un rayon donné. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Circle.GetPerimeter()
~~~
Cette fonction possède un seul argument :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cercle | 14.1 |

Voici un exemple d'utilisation :

C#
~~~ cs
double circlePerimeter = Maths.Circle.GetPerimeter(11.2);
~~~
VB
~~~ vb
Dim circlePerimeter As Double = Maths.Circle.GetPerimeter(11.2)
~~~
[Retour en haut](#table-des-matières)
## Triangle
### a. GetArea
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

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

Voici un exemple d'utilisation :

C#
~~~ cs
double triangleArea = Maths.Triangle.GetArea(5.48, 4.12);
~~~
VB
~~~ vb
Dim triangleArea As Double = Maths.Triangle.GetArea(5.48, 4.12)
~~~
[Retour en haut](#table-des-matières)
### b. GetPerimeter
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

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

Voici un exemple d'utilisation :

C#
~~~ cs
double trianglePerimeter = Maths.Triangle.GetPerimeter(5.48, 4.12, 6);
~~~
VB
~~~ vb
Dim trianglePerimeter As Double = Maths.Triangle.GetPerimeter(5.48, 4.12, 6)
~~~
[Retour en haut](#table-des-matières)
### c. IsBuildable
**Cette fonction est disponible dans les versions 1.3 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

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
bool isBuildable = Maths.Triangle.IsBuildable(4.5, 9.1, 12.45);
~~~
VB
~~~ vb
Dim isBuildable As Bool = Maths.Triangle.IsBuildable(4.5, 9.1, 12.45)
~~~
[Retour en haut](#table-des-matières)
## Cube
### a. GetVolume
**Cette fonction est disponible dans les versions 1.8 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetVolume()` permet de calculer le volume d'un cube ou d'une forme cubique, tel un pavé droit par exemple. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Cube.GetVolume()
~~~

Cette fonction possède deux variantes :

**Variante 1**
~~~ cs
GetVolume(double side, double height) {...}
~~~
Voici les arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | side | Côté du cube | 7.1 |
| double | height | Hauteur du cube | 3.8 |

**Variante 2**
~~~ cs
GetVolume(double side) {...}
~~~
Voici les arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | side | Côté du cube | 8 |

Voici un exemple d'utilisation :

C#
~~~ cs
// Dans le cas d'un pavé droit
double volume = Maths.Cube.GetVolume(12, 14);

// Dans le cas d'un cube
double volumeCube = Maths.Cube.GetVolume(12);
~~~
VB
~~~ vb
' Dans le cas d'un pavé droit
Dim volume As Double = Maths.Cube.GetVolume(12, 14)

' Dans le cas d'un pavé droit
Dim volumeCube As Double = Maths.Cube.GetVolume(12)
~~~
[Retour en haut](#table-des-matières)
### b. GetEdge
**Cette fonction est disponible dans les versions 1.8.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetEdge()` permet de calculer le bord d'un cube. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Cube.GetEdge()
~~~
Elle possède un argument :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | area | Aire du cube | 41.5 |

Voici un exemple d'utilisation :

C#
~~~ cs
double areaBase = Maths.Cube.GetEdge(31);
~~~
VB
~~~ vb
Dim areaBase As Double = Maths.Cube.GetEdge(31)
~~~
[Retour en haut](#table-des-matières)
## Cylinder
### a. GetVolume
**Cette fonction est disponible dans les versions 1.8 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetVolume()` permet de calculer le volume d'un cylindre. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Cylinder.GetVolume()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cylindre | 4.5 |
| double | height | Hauteur du cylindre | 7 |

Voici un exemple d'utilisation :

C#
~~~ cs
// Obtenir le volume d'un cylindre
double volume = Maths.Cylinder.GetVolume(13, 5);
~~~
VB
~~~ vb
' Obtenir le volume d'un cylindre
Dim volume As Double = Maths.Cylinder.GetVolume(13, 5)
~~~
[Retour en haut](#table-des-matières)
### b. GetHeight
**Cette fonction est disponible dans les versions 1.8.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetHeight()` permet de calculer la hauteur d'un cylindre. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Cylinder.GetHeight()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cylindre | 4.5 |
| double | area | Aire du cylindre | 21 |

Voici un exemple d'utilisation :

C#
~~~ cs
double height = Maths.Cylinder.GetHeight(5, 21);
~~~
VB
~~~ vb
Dim height As Double = Maths.Cylinder.GetHeight(5, 21)
~~~
[Retour en haut](#table-des-matières)
### c. GetBaseArea
**Cette fonction est disponible dans les versions 1.8.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetBaseArea()` permet de calculer l'aire de la base d'un cylindre. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Cylinder.GetBaseArea()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | radius | Rayon du cylindre | 12 |

Voici un exemple d'utilisation :

C#
~~~ cs
double baseArea = Maths.Cylinder.GetBaseArea(10);
~~~
VB
~~~ vb
Dim baseArea As Double = Maths.Cylinder.GetBaseArea(10)
~~~
[Retour en haut](#table-des-matières)
## Pyramid
### a. GetVolume
**Cette fonction est disponible dans les versions 1.8 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetVolume()` permet de calculer le volume d'une pyramide. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Pyramid.GetVolume()
~~~
Elle possède trois arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | lenght | Longeur de la pyramide | 4.5 |
| double | width | Largeur de la pyramide | 7 |
| double | height | Hauteur de la pyramide | 8.9 |

Voici un exemple d'utilisation :

C#
~~~ cs
// Obtenir le volume d'une pyramide
double volume = Maths.Pyramid.GetVolume(13, 5, 15);
~~~
VB
~~~ vb
' Obtenir le volume d'une pyramide
Dim volume As Double = Maths.Pyramid.GetVolume(13, 5, 15)
~~~
[Retour en haut](#table-des-matières)
### b. GetHeight
**Cette fonction est disponible dans les versions 1.8.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetHeight()` permet de calculer la hauteur d'une pyamide. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Pyramid.GetHeight()
~~~
Elle possède trois arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | lenght | Longeur de la pyramide | 4.5 |
| double | width | Largeur de la pyramide | 7 |
| double | volume | Volume de la pyramide | 8.9 |

Voici un exemple d'utilisation :

C#
~~~ cs
double height = Maths.Pyramid.GetHeight(10, 10, 100).
~~~
VB
~~~ vb
Dim height As Double = Maths.Pyramid.GetHeight(10, 10, 100)
~~~
[Retour en haut](#table-des-matières)
### c. GetLenghtBase
**Cette fonction est disponible dans les versions 1.8.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetLenghtBase()` permet de calculer la longueur de la base d'une pyramide. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Pyramid.GetLenghtBase()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | areaBase | Aire de la base | 9.9 |
| double | width | Largeur | 12 |

Voici un exemple d'utilisation :

C#
~~~ cs
double lenghtBase = Maths.Pyramid.GetLenghtBase(100, 10);
~~~
VB
~~~ vb
Dim lenghtBase As Double = Maths.Pyramid.GetLenghtBase(100, 10)
~~~
[Retour en haut](#table-des-matières)
### d. GetWidthBase
**Cette fonction est disponible dans les versions 1.8.1 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La fonction `GetWidthBase()` permet de calculer la largeur de la base d'une pyramide. Elle retourne une valeur de type `double`.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Maths.Pyramid.GetWidthBase()
~~~
Elle possède deux arguments :
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| double | areaBase | Aire de la base | 6.1 |
| double | lenght | Longueur | 15 |

Voici un exemple d'utilisation :

C#
~~~ cs
double widthBase = Maths.Pyramid.GetWidthBase(100, 10);
~~~
VB
~~~ vb
Dim widthBase As Double = Maths.Pyramid.GetWidthBase(100, 10)
~~~
[Retour en haut](#table-des-matières)