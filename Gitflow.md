## Branches

* `main` branch
* `develop` branch
* `feature/` branches
* `hotfix/` branches

### Branches Aanmaken
Nieuwe branches worden **altijd** aangemaakt met develop als basis.

Branch namen worden volledig met kleine letters geschreven zonder spaties, gebruik dashes(-) tussen woorden. Begin branch namen altijd met de desbetreffende prefix, zoals beschreven hieronder. (kebab-casing)

## Pull requests
Pull requests worden alleen aangemaakt als de nieuwe feature/hotfix is getest, pull requests kunnen alleen worden gemerged door iemand *anders*, je kan niet je eigen branches mergen.

Je hoeft je niet in eerste instantie te houden aan de [Code Conventions](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Conventions), zolang deze maar later worden aangepast in een improvement userstory.

## Merge conflicts
Kies bij een merge conflict altijd voor de nieuwste files, probeer alle logica te waarborgen en zorg er voor dat er niks breekt, merge altijd eerst develop naar jouw branch voordat je een pull request maakt om merge conflicts te voorkomen

Prefix Voorbeeld | Uitleg 
:-----------|:------------
main                  | Op de main branch staat de huidige release versie van de game.
develop                 | Hier zit altijd de laatste, gemergde versie van ons project in. Je kan niet pushen naar develop, je kan alleen mergen naar develop
feature/branch-name     | Feature branches worden aangemaakt voor User Stories. De branch naam vertegenwoordigd wat de feature toevoegd. Voorbeeld: `feature/level-reloader`
hotfix/branch-name      | Hotfix branches zijn voor kleine aanpassingen, voornamelijk gebruikt voor het fixen van bugs. Levensduur van hotfix branches is minder dan één dag. Voorbeeld: `hotfix/grab-after-reload`
