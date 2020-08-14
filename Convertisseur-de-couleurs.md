## Table des matières
- [Introduction](#introduction)
- [Classes et structures](#classes-et-structures)
  - [ColorsConverter](#ColorsConverter)
    - [a. RGBtoHEX](#a-rgbtohex)
    - [b. HEXtoRGB](#b-hextorgb)
    - [c. RGBtoHSV](#c-rgbtohsv)
    - [d. HEXtoHSV](#d-hextohsv)
  - [HEXColor](#hexcolor)
    - [a. FromRGB](#a-fromrgb)
  - [HSVColor](#hsvcolor)
    - [a. FromRGB](#a-fromrgb-1)
****
## Introduction
Pour pouvoir utiliser les diverses fonctionnalités permettant de convertir des types de couleurs, vous devez utiliser la version 1.5.x (ou ultrieure) de LeoCorpLibrary et ajouter ceci en haut de votre fichier de code :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
## Classes et structures
Pour convertir des couleurs, LeoCorpLibrary utilise des classes/Structures personnalisées.
### ColorsConverter
`ColorsConverter` est une classe qui regroupe toutes les fonctions qui permettent de convertir des types de couleurs, comme le RGB, le HEX, etc...
#### a. RGBtoHEX
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de convertir une couleur RGB en couleur HEX. Elle retourne une valeur [`HEXColor`](#hexcolor). 
Elle se situe dans : 
~~~ cs
LeoCorpLibrary.ColorsConverter.RGBtoHEX()
~~~
Il existe deux variantes de cette fonction :

**Variante 1 :**
~~~ cs
ColorsConverter.RGBtoHEX(Color color) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| Color | color | Couleur |

**Variante 2 :**
~~~ cs
ColorsConverter.RGBtoHEX(int red, int green, int blue) {...}
~~~
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| int | red | Rouge | 125 |
| int | green | Vert | 45 |
| int | blue | Bleu | 255 |

Vous pouvez donc utiliser la structure `System.Drawing.Color` ou mettre les trois valeurs directement.
> Note : Si, dans la seconde variante, vous mettez une valeur inccorecte, l'exception [`RGBInvalidValueException`](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Exceptions#rgbinvalidvalueexception) sera levée.

Exemple d'utilisation :

C#
~~~ cs
// Exemple 1 :
HEXColor hexColor = ColorsConverter.RGBtoHEX(125, 45, 255);
Console.WriteLine(hexColor.Value); // Ecrire la valeur
// Exemple 2 :
Color color = Color.FromArgb(125, 45, 255)
HEXColor hexColor = ColorsConverter.RGBtoHEX(color);
Console.WriteLine(hexColor.Value); // Ecrire la valeur
~~~
VB
~~~ vb
' Exemple 1 :
Dim hexColor As HEXColor = ColorsConverter.RGBtoHEX(125, 45, 255)
Console.WriteLine(hexColor.Value) ' Ecrire la valeur
' Exemple 2 :
Dim color As Color = Color.FromArgb(125, 45, 255)
HEXColor hexColor As HEXColor = ColorsConverter.RGBtoHEX(color)
Console.WriteLine(hexColor.Value) ' Ecrire la valeur
~~~
[Retour en haut](#table-des-matières)
#### b. HEXtoRGB
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de convertir une couleur HEX en couleur RGB. Elle retourne une valeur `Color`.

Elle se situe dans : 
~~~ cs
LeoCorpLibrary.ColorsConverter.RGBtoHEX()
~~~
 Elle ne prend qu'un seul paramètre :

| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| [HEXColor](#hexcolor) | hexColor | Couleur HEX |
> Note : Si vous mettez une valeur inccorecte pour `hexColor`, l'exception [`HEXInvalidValueException`](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Exceptions#hexinvalidvalueexception) sera levée.

Exemple d'utilisation :

C#
~~~ cs
HEXColor hexColor = new HEXColor();
hexColor.Value = "ffffff";
Color color = ColorsConverter.HEXtoRGB(hexColor);
~~~
VB
~~~ vb
Dim hexColor As HEXColor = New HEXColor()
hexColor.Value = "ffffff"
Dim color As Color = ColorsConverter.HEXtoRGB(hexColor)
~~~
[Retour en haut](#table-des-matières)
#### c. RGBtoHSV
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de convertir une couleur RGB en couleur HSV. Elle retourne une valeur [`HSVColor`](#hsvcolor).

Elle se situe dans :
~~~ cs
LeoCorpLibrary.ColorsConverter.RGBtoHSV()
~~~
Il existe deux variantes de cette fonction :

**Variante 1 :**
~~~ cs
ColorsConverter.RGBtoHSV(Color color) {...}
~~~
| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| Color | color | Couleur |

**Variante 2 :**
~~~ cs
ColorsConverter.RGBtoHSV(int red, int green, int blue) {...}
~~~
| Valeur | Paramètre | Description | Exemple |
| :----: | :-------: | :---------: | :-----: |
| int | red | Rouge | 125 |
| int | green | Vert | 45 |
| int | blue | Bleu | 255 |

Vous pouvez donc utiliser la structure `System.Drawing.Color` ou mettre les trois valeurs directement.
> Note : Si, dans la seconde variante, vous mettez une valeur inccorecte, l'exception [`RGBInvalidValueException`](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Exceptions#rgbinvalidvalueexception) sera levée.

Exemple d'utilisation :

C#
~~~ cs
// Exemple 1 :
HSVColor hsvColor = ColorsConverter.RGBtoHSV(125, 45, 255);
// Exemple 2 :
Color color = Color.FromArgb(125, 45, 255)
HSVColor hsvColor = ColorsConverter.RGBtoHSV(color);
~~~
VB
~~~ vb
' Exemple 1 :
Dim hsvColor As HSVColor = ColorsConverter.RGBtoHSV(125, 45, 255)
' Exemple 2 :
Dim color As Color = Color.FromArgb(125, 45, 255)
HSVColor hsvColor As HSVColor = ColorsConverter.RGBtoHSV(color)
~~~
[Retour en haut](#table-des-matières)
#### d. HEXtoHSV
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette focntion permet de convertir une couleur HEX en couleur HSV. Elle retourne une valeur [`HSVColor`](#hsvcolor)

Elle se situe dans :
~~~ cs
LeoCorpLibrary.ColorsConverter.HEXtoHSV()
~~~
Elle ne possède qu'un seul paramètre :

| Valeur | Paramètre | Description |
| :----: | :-------: | :---------: |
| [HEXColor](#hexcolor) | hexColor | Couleur HEX |

> Note : Si vous mettez une valeur inccorecte pour `hexColor`, l'exception [`HEXInvalidValueException`](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Exceptions#hexinvalidvalueexception) sera levée.

Exemple d'utilisation :

C#
~~~ cs
HEXColor hexColor = new HEXColor();
hexColor.Value = "ffffff";
HSVColor hsvColor = ColorsConverter.HEXtoHSV(hexColor);
~~~
VB
~~~ vb
Dim hexColor As HEXColor = New HEXColor()
hexColor.Value = "ffffff"
HSVColor hsvColor = ColorsConverter.HEXtoHSV(hexColor)
~~~
[Retour en haut](#table-des-matières)
### HEXColor
La structure HEXColor permet à certaines méthodes de fonctionner correctement. Elle stocke la valeur HEX sous forme de `string`.

Pour accèder à la valeur HEX, vous pouvez utiliser cet exemple :

C#
~~~ cs
HEXColor hexColor = ColorsConverter.RGBtoHEX(125, 12, 255);
Console.WriteLine(hexColor.Value);
~~~
VB
~~~ vb
Dim hexColor As HEXColor = ColorsConverter.RGBtoHEX(125, 12, 255)
Console.WriteLine(hexColor.Value)
~~~
#### a. FromRGB
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de créer une couleur HEX à partir d'une couleur RGB.
Elle retourne une valeur HEXColor.

Elle se situe dans :

~~~ cs
LeoCorpLibrary.HEXColor.FromRGB()
~~~
Il existe deux variante de cette méthode :

**Variante 1**
~~~ cs
HEXColor.FromRGB(Color color) {...}
~~~
**Variante 2**
~~~ cs
HEXColor.FromRGB(int red, int green, int blue) {...}
~~~
Vous pouvez donc utiliser la structure `System.Drawing.Color` ou mettre les trois valeurs directement.
> Note : Si, dans la seconde variante, vous mettez une valeur inccorecte, l'exception [`RGBInvalidValueException`](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Exceptions#rgbinvalidvalueexception) sera levée.

Exemple d'utilisation :

C#
~~~ cs
// Exemple 1 :
Color color = Color.FromRGB(125, 12, 255);
HEXColor hexColor = HEXColor.FromRGB(color);
// Exemple 2 :
HEXColor hexColor = HEXColor.FromRGB(125, 12, 255);
~~~
VB
~~~ vb
' Exemple 1 :
Dim color As Color = Color.FromRGB(125, 12, 255)
Dim hexColor As HEXColor = HEXColor.FromRGB(color)
' Exemple 2 :
Dim hexColor As HEXColor = HEXColor.FromRGB(125, 12, 255)
~~~
[Retour en haut](#table-des-matières)
### HSVColor
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

La structure HSVColor permet à certaines méthodes de fonctionner correctment et de stocker les informations d'une couleur HSV :
- **H**ue
- **S**aturation
- **V**alue

Voici une exemple de code qui permet d'obtenir ces valeurs :

C#
~~~ cs
HSVColor hsvColor = ColorsConverter.RGBtoHSV(125, 12, 255);
Console.WriteLine(hsvColor.Hue.ToString() + "\n" + hsvColor.Saturation.ToString() + "\n" + hsvColor.Value.ToString());
~~~
VB
~~~ vb
Dim hsvColor As HSVColor = ColorsConverter.RGBtoHSV(125, 12, 255)
Console.WriteLine(hsvColor.Hue.ToString() + vbNewLine + hsvColor.Saturation.ToString() + vbNewLine + hsvColor.Value.ToString())
~~~
[Retour en haut](#table-des-matières)
#### a. FromRGB
**Cette fonction est disponible dans les versions 1.5 et +.**

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette fonction permet de créer une couleur HSV à partir d'une couleur RGB.
Elle retourne une valeur HSVColor.

Elle se situe dans :

~~~ cs
LeoCorpLibrary.HSVColor.FromRGB()
~~~
Il existe deux variante de cette méthode :

**Variante 1**
~~~ cs
HSVColor.FromRGB(Color color) {...}
~~~
**Variante 2**
~~~ cs
HSVColor.FromRGB(int red, int green, int blue) {...}
~~~
Vous pouvez donc utiliser la structure `System.Drawing.Color` ou mettre les trois valeurs directement.
> Note : Si, dans la seconde variante, vous mettez une valeur inccorecte, l'exception [`RGBInvalidValueException`](https://github.com/Leo-Corporation/LeoCorpLibrary/wiki/Exceptions#rgbinvalidvalueexception) sera levée.

Exemple d'utilisation :

C#
~~~ cs
// Exemple 1 :
Color color = Color.FromRGB(125, 12, 255);
HSVColor hsvColor = HSVColor.FromRGB(color);
// Exemple 2 :
HSVColor hsvColor = HSVColor.FromRGB(125, 12, 255);
~~~
VB
~~~ vb
' Exemple 1 :
Dim color As Color = Color.FromRGB(125, 12, 255)
Dim hsvColor As HSVColor = HSVColor.FromRGB(color)
' Exemple 2 :
Dim hsvColor As HSVColor = HSVColor.FromRGB(125, 12, 255)
~~~
[Retour en haut](#table-des-matières)