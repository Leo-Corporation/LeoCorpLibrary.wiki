## Table des matières
- [Introduction](#introduction)
- [Fonctions](#fonctions)
  * [a. IsAvailable](#a-isavailable)
****
## Introduction
Lors du développement d'un logiciel, vous aurez probablement besoin d'un système de mise à jour. C'est pour cela que LeoCorpLibrary comporte des fonctions à ce sujet. Le système de recherche de mises à jour va vous permettre de savoir au programme, s'il est à jour ou non.
> Attention : Toutes les fonctions liées aux systèmes de mises à jour sont toujours en cours de développement, ce qui signifie que les fonctions ne sont peut-être pas adaptées à ce que vous recherchez. Vous pouvez toujours jeter un coup d'oeil au [code source](https://github.com/Leo-Corporation/LeoCorpLibrary/blob/master/LeoCorpLibrary/Update.cs) pour le réutiliser et l'adapter à vos besoins.

Pour utiliser les dfférentes foncctions de LeoCorpLibrary, vous devez insérer cette ligne, tout en haut de la page où vous travaillez :

C#
~~~ cs
using LeoCorpLibrary;
~~~
VB
~~~ vb
Imports LeoCorpLibrary
~~~

## Fonctions
**Attention :** Avant de commencer, veuillez à ce que la référence `LeoCorpLibrary` soit bien présente dans votre projet.
### a. IsAvailable
La fonction ``IsAvailable()`` vous permet de vérifier si des mises à jour sont disponibles pour votre logiciel. Elle se situe dans :
~~~ cs
LeoCorpLibrary.Update.IsAvailable()
~~~
Cette fonction a besoin des paramètres suivants dans l'ordre :
| Type | Paramètre | Description | Exemple |
| :--: | :-------: | :---------: | :-----: |
| string | version | Version actuelle du logiciel | "1.0.0.0"
| string | lastVersion | Dernière version du logiciel | "1.1.0.0"