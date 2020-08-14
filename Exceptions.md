## Table des matières
- [Introduction](#introduction)
- [ColorsConverter](#colorconverter)
  - [RGBInvalidValueException](#rgbinvalidvalueexception)
  - [HEXInvalidValueException](#hexinvalidvalueexception)
****
## Introduction
Cette page explique un peu plus en détails pourquoi sont faites ces exceptions.

Veillez à avoir inclut cette ligne de code tout en haut de fichier :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~
[Retour en haut](#table-des-matières)
## ColorsConverter
Dans cette section, vous retrouverez toutes les exceptions levées en cas de problème.
### RGBInvalidValueException

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette exception est levée lorsqu'une valeur, `int` par exemple, n'a pas un format RGB valide : le nombre doit être entre 0 et 255 *inclut*.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Exceptions.RGBInvalidValueException
~~~

Voici comment utiliser cette exception :

C#
~~~ cs
throw new RGBInvalidValueException("Message ici");
~~~
VB
~~~ vb
Throw New RGBInvalidValueException("Message ici")
~~~
[Retour en haut](#table-des-matières)
### HEXInvalidValueException

<details>
<summary>Compatibilité</summary>

| Framework | Compatibilité |
| :-----------: | :--------------: |
| .NET Framework 4.7.2 | ✔ Compatible |
| .NET Core 3.1 | ✔ Compatible |
</details>

Cette exception est levée lorsqu'une valeur `string` n'a pas un format qui correspond à une valeur HEX valide : La valeur n'est pas un code HEX par exemple.

Elle se situe dans :
~~~ cs
LeoCorpLibrary.Exceptions.HEXInvalidValueException
~~~
Voici comment utiliser cette exception :

C#
~~~ cs
throw new HEXInvalidValueException("Message ici");
~~~
VB
~~~ vb
Throw New HEXInvalidValueException("Message ici")
~~~
[Retour en haut](#table-des-matières)