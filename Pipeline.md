## Rollen

| Rol          | Naam | Beschrijving |
|--------------|--------|-------------|
| Artist / Product Owner | Ahmet     | Communicatie met de klant, en maakt art assets o.a. concepten en de arena |
| Developer / Lead Dev     | Timothy   | Checkt of code zich houdt aan de Code Conventies voordat MR's gemerged worden en maakt de match 3 mechanic |
| Artist / Lead Art     | Cicerio   | Let op dat alle models en textures correct in Unity staan en maakt art assets o.a. de speler robot en de match 3 frame |
| Developer / Scrum Master | Ferron    | Schrijft en checkt de Trello board, Noteert de Standup en Standdowns, maakt ook supporting gameplay mechanics |
| Artist       | Renzo     | Maken van art assets o.a. de tiles en background art |
| Artist       | Delainy   | Maken van art assets o.a. de enemy robot |
| Developer    | Noah      | Maakt systemen voor gameplay o.a. de part system en UI |
| Developer    | Teffer    | Maakt mechanics voor gameplay o.a. de rank system |

## Externe Rollen

| Rol          | Naam | Beschrijving |
|--------------|--------|-------------|
| Klant        | Ramses    | Opdrachtgever |
| Examinator   | Erwin     | Beoordelaar |

## Software

| Naam | Versie | Beschrijving |
| -- | -- | -- |
| Unity | 2023.2.22f1 | Game Engine |
| Jetbrains Rider | / | IDE |
| VS Community | / | IDE |
| Blender | / | 3D Software |
| Miro | / | Moodboards, SCRUM, documentatie, style keuzes en meer, een soort whiteboard |
| Trello | / | Takenverdeling en SCRUM |
| Word | / | Ook documentatie en SCRUM, voornamelijk voor de artists |
| Teams | / | Communicatie met school en updates over aanwezigheid etc. |
| Discord | / | Informele communicatie tussen het team en de game |

## Development Implementation

Code wordt gemaakt in een `feature/feature-naam` of `hotfix/hotfix-naam` branch, die wordt **alleen** door middel van een pull request gemerged in de [develop](https://github.com/TimothyKuijper/bits-and-bots/tree/develop) branch.

[main](https://github.com/TimothyKuijper/bits-and-bots/tree/main) branch wordt **alleen** gebruikt voor releases, waar alle code werkt en het spel speelbaar is.

## Art Implementation

Art wordt via een `feature/art-naam` branch gepusht, waarna een merge request naar [develop](https://github.com/TimothyKuijper/bits-and-bots/tree/develop) gemaakt kan worden waar anderen checken of het aan de [asset conventions](https://github.com/TimothyKuijper/bits-and-bots/wiki/Asset-Conventions) voldoet.

Art wordt in kleine delen gepusht om snel in de game te komen.

