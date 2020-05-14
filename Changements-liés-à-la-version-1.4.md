## Changements liés à la version 1.4
### Introduction
La version 1.4 de LeoCorpLibrary a apporté de nouveau changements à l'ogranisation du code. Cela singifie que vous devrez reécrire les morceaux de codes utilisant la bibliothèque.
### Quels sont les changements ?
Nous avons modifié les classes en `static`, ce qui signifie que vous n'avez plus besoin d'utiliser le mot clé `new` à chaque fois que vous devez appeler une fonction. L'utilisation est donc plus simple.

Voici un exemple :

**Avant (C#)**
~~~ cs
new Maths().Sum(1, 2, 2.2);
~~~
**Après (C#)**
~~~ cs
Maths.Sum(1, 2, 2.2);
~~~
La même chose s'applique pour le Visual Basic :

**Avant (Visual Basic)**
~~~ vb
New Maths().Sum(1, 2, 2.2)
~~~
**Après (Visual Basic)**
~~~ vb
Maths.Sum(1, 2, 2.2)
~~~
Nous avons également ajouté des descriptions aux méthodes et aux paramètres de ces dernières, pour que vous disposer d'indications directement dans le code.

Après la mise à jour vers la version 1.4, votre IDE vous singalera des erreurs si vous venez de version antérieurs. Si votre code est déjà adapté à la version 1.4, il n'y a normalement aucun problèmes.