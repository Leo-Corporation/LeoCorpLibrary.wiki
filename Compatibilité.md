# Compatibilité
## Introduction
LeoCorpLibrary 2.0 et +, vous offre la possibilité d'utiliser ses fonctionnalités dans deux frameworks :

- .NET Framework 4.7.2
- .NET Core 3.1

Certaines fonctionnalités peuvent ne pas être compatibles avec .NET Core, c'est pour cela que dans la documentation, dans chaque méthode, vous pouvez voir si la méthode est compatible.
> Note : La liste ci-dessus peut être mise à jour à n'importe quel moment.

## Systèmes d'exploitations supportés
Voici les systèmes d'exploitations, et leur compatibilité avec LeoCorpLibrary :

| OS | Compatible |
| :-: | :-: |
| Windows | ✔ Compatible |
| macOS | ❌ Incompatible |
| Linux | ❌ Incompatible |

LeoCorpLibrary utilise `Microsoft.NET.Sdk.WindowsDesktop`, de ce fait, LeoCorpLibrary n'est compatible qu'avec les applications du bureau Windows.
> Note : Même si certaines méthodes n'ont pas besoin des fonctionnalités de SDK, elle ne sont pas compatibles avec les OS autre que Windows.