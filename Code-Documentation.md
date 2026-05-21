# Tick Systeem
> Gemaakt en geschreven door Ferron

## [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#tick-system)

## Visual Sheet
<img width="640" height="360" alt="ticksystem-bg" src="https://github.com/user-attachments/assets/0e4afcc1-79aa-4aa3-9e4c-12e12fc476be" />

## Tick Pattern
Tick patterns zijn een lijst van 'Ticks', iedere tick heeft een float voor Damage en Duration. Deze lijst kan gebruikt worden in de TickRunner om TickPatterns af te spelen.

<img width="340" height="410" alt="image" src="https://github.com/user-attachments/assets/28a7dd25-a629-4ecb-b0da-6421a333c99c" />

### [`TickPattern`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/TickSystem/TickPattern.cs)
#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `Ticks` | `public` | `List<Tick>` | Een lijst aan ticks |

### [`Tick`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/TickSystem/Tick.cs)
#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `Damage` | `public` | `float` | Hoeveel damage deze 'attack' doet tegen de speler |
| `Duration` | `public` | `float` | Hoelang het duurt voordat de volgende `Tick` wordt opgeroepen |

## Tick Runner

De TickRunner is een script die `TickPattern`s afspeelt en een UnityEvent execute.

<img width="366" height="436" alt="579105169-1154af3a-c622-4822-befe-306bf88d111e" src="https://github.com/user-attachments/assets/7b1b8d10-0991-41ab-80d3-9750ca1fa027" />

### [`TickRunner`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/TickSystem/TickRunner.cs)
#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `OnAttack` | `public` | `UnityEvent<float>` | Het UnityEvent dat wordt ge-execute als er een Tick afspeelt, met als float de damage * de damageMultiplier |
| `tickPattern` | `private` | `TickPattern` | De ScriptableObject die wordt afgespeelt |
| `speedMultiplier` | `private` | `TickPattern` | Met hoeveel de speed van de tick wordt vermenigvuldigt |
| `damageMultiplier` | `private` | `TickPattern` | Met hoeveel de damage van de tick wordt vermenigvuldigt |
| `_runTickCoroutine` | `private` | `Coroutine` | De Coroutine die de TickPattern afspeelt |

# Battle Bar
> Gemaakt en geschreven door Ferron

De battle bar is het hart van het gevecht, en geeft een visuele manier om te zien of je wint of verliest. De battle bar begint altijd op 50, en tijdens het gevecht maakt de speler matches die dit getal verhoogd, en de vijand valt aan om dit getal te verlagen. Het gevecht wordt beslist door wie als eerste de bar vol krijgt, voor de speler is dat 100, en voor de vijand 0. 

<img width="456" height="146" alt="20260517-2055-11 4837186" src="https://github.com/user-attachments/assets/c3992707-c6f4-46b0-abe9-3f34518b2bdc" />

## [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#battle-bar)

## Visual Sheet
<img width="640" height="360" alt="battlebar-bg" src="https://github.com/user-attachments/assets/9f4ba400-3a0f-4c3c-8dde-0e68129c9d8a" />

## [`BattleBar`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/BattleBar/BattleBar.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `OnBarFull` | `public` | `UnityEvent<EntityType>` | Wordt gecalled als `_barFillAmount` 0 (Enemy wint) of 100 (Player wint) is |
| `OnBarChanged` | `public` | `UnityEvent<EntityType, float>` | Een UnityEvent die gecalled wordt als `_barFillAmount` veranderd |
| `battleBarMaterial` | `private` | `Material` | De ShaderGraph material die wordt aangepast als `Add()` wordt gecalled |
| `_barFillAmount` | `private` | `float` | De waarde van de huidige battle bar van 0-100, `OnBarFull` for gecalled als deze value 0 of 100 is |
| `_sliderTween` | `private` | `Coroutine` | Een gestashte versie van de `Tween` op de battle bar zodat deze gestopt kan worden als er snel weer een andere tween komt |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `Add(type, amount)` | `public` | `void` | Drukt de battle bar een bepaalde kant op gebaseerd op EntityType, plus voor EntityType.Player, min voor EntityType.Enemy |
| `ResetBar()` | `public` | `void` | Zet de value van `_barFillAmount` terug naar 50 |

## Slider en Shader

In eerste instantie was de Battle Bar een slider met een duidelijke middenlijn, maar dit is later veranderd naar een ShaderGraph om het mooier te maken

<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/7f62c8a2-600e-4d06-bf5f-5d3fdb2c59e5" />
<br>
<img width="400" height="286" alt="ezgif-121e5e6119855310" src="https://github.com/user-attachments/assets/ec0d8c04-7a45-482d-8cc0-25b416903527" />

## Enums

De battle bar gebruik nu een Enum genaamd `EntityType`, dit was eerst een bool, maar om onduidelijkheid te voorkomen heb ik dit later aangepast naar een Enum, waardoor de code er veel netter en leesbaarder uitziet: ``bar.Add(EntityType.Player, 5f);`` ipv ``bar.Add(true, 5f);``

# Winnen en Verliezen

Winnen en verliezen wordt gehandled door een simpel script die haakt aan de UnityEvents van de Battle Bar en vervolgens het bijbehorende menu het scherm in tweened.

<img width="500" height="446" alt="ezgif-37cdb96e4821f5c5" src="https://github.com/user-attachments/assets/144d3e39-db82-4316-a4cf-0751d9b17b4a" />

## [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#winnen-en-verliezen)

## Visual Sheet
<img width="640" height="360" alt="winlose-bg" src="https://github.com/user-attachments/assets/f9af7040-0159-4489-ae58-0d534d2b1a21" />

## [`WinLoseArena`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Framework/WinLoseArena.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `WinScreen` | `public` | `Transform` | Het scherm model als de speler wint |
| `LoseScreen` | `public` | `Transform` | Het scherm model als de speler verliest |
| `SelectUI` | `public` | `GameObject` | De echte knoppen in de Canvas UI waar de speler op kan klikken |
| `BattleBar` | `public` | `BattleBar` | Wordt gebruikt om `ShowMenu` aan `OnBarFull` te haken, waardoor er geen extra logica nodig is |
| `Transition` | `public` | `Transition` | De YAUTL transition object die gebruikt wordt in `LoadSceneTransitioned` om naar de main menu te gaan |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `ShowMenu(type)` | `public` | `void` | Tweened een menu naar beneden, `WinScreen` voor `EntityType.Player`, `LoseScreen` voor `EntityType.Enemy` |
| `LoadSceneTransitioned(index)` | `public` | `void` | Laad een menu gebaseerd op buildIndex, maar voert daarvoor ook een transition uit met YAUTL. |

# Part System

> Gemaakt en geschreven door Noah

## [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#part-system)

## Visual Sheet

<img width="70%" height="auto" alt="Parts" src="https://github.com/user-attachments/assets/e0b6dda2-a8b4-4caa-9afd-c255fd608b58" />

## Part Objects

`Parts` (onderdelen) bevatten data die nodig is om moeilijkheid en waardes voor in gevechten te calculeren. Elk onderdeel heeft ook een reden nodig om te onderhouden of upgraden. Daarnaast moeten de kosten van een onderdeel ook berekend worden. Een onderdeel is een `ScriptrableObject`, waardoor we makkelijk in de editor nieuwe onderdelen kunnen toevoegen en oude kunnen balanceren.

Veel variabelen zijn in makkelijk-om-te-zetten-naar-tekst data types, waardoor we direct met onze saving oplossing (thirdparty systeem [`PersistentData`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/ThirdParty/Yakapedia/PersistentData.cs)) de speler hun onderdelen kunnen opslaan.

<img width="483" height="302" alt="image" src="https://github.com/user-attachments/assets/f70a8970-9975-4733-8150-782f49f32b1a" />

### [`Part`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/Part.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `PartType` | `public` | `enum` | `Enum` dat alle types bevat die een onderdeel kan zijn. Reden hiervoor is om een web van inheritence te voorkomen en makkelijk is om aan te passen in editor. | 
| `PartName` | `public` | `string` | De naam van een onderdeel dat voor de speler zichtbaar is. Geeft wat persoonlijkheid aan elk onderdeel en onderscheid. |
| `PartColor` | `public` | `string` | Een kleur, dat voor de zelfde reden als de naam gebruikt word. Een `string` voor opslaan in HEX, om direct als text op te slaan. |
| `Type` | `public` | `PartType` | Het type van een onderdeel. Gebruikt `PartType` (zie kolom 1). |
| `Rarity` | `public` | `integer` | Wordt gebruikt om kosten van onderdeel te berekenen. |
| `Value` | `public` | `float` | Wordt gebruikt als damage dat een onderdeel doet. |
| `BreakModifier` | `public` | `float` | De * som waarde als een onderdeel kapot is (zie methods) |
| `MaxPartHealth` | `public` | `integer` | De maximale gezondheid van een onderdeel. |
| `CurrentPartHealth` | `private` | `integer` | De originele gezondheid van een onderdeel. Wordt intern gebruikt om de huidige gezondheid van een onderdeel op te slaan. |
| `PartHealth` | `public setget` | `integer` | De huidige gezondheid van een onderdeel. Deze is niet zichtbaar in de editor maar wel `public`, en word altijd gebruikt om de huidige gezondheid van een onderdeel in code te pakken van buiten. |
| `IsDamaged` | `public get` | `bool` | Of een onderdeel zijn huidige gezondheid onder het maximaal is. |
| `IsBroken` | `public get` | `bool` | Of een onderdeel zijn huidige gezondheid 0 is. |

Er zijn 5 verschillende `PartTypes`:

* Head
* Weapon
* Body
* MovementModule
* Cpu

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `GetPartValue()` | `public` | `float` | De huidige damage (value) die een onderdeel kan doen. Als het onderdeel kapot is wordt het * BreakModifier gedaan. |

## Scaling (PartUtility)

[Onderdelen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-system) moeten geschaald kunnen worden op de speler zijn rang zodat de speler steeds sterkere onderdelen kan verkrijgen. Daarnaast moet de rarity van een onderdeel ook geschaald worden zodat sommige onderdelen duurder dan anderen zijn. Scaling word gedaan in de class [`PartUtility`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/PartUtility.cs) via een statische methode, waardoor we van waar dan ook een een onderdeel omhoog of omlaag kunnen schalen. Deze class kan later eventueel ook gebruikt worden om meer behulpzame methodes te creëren voor het aanpassen van onderdelen.

<img width="600" height="350" alt="20260402-1226-11 6294967" src="https://github.com/user-attachments/assets/82aa9eb6-5ae6-40dd-9c0a-c77274d05577" />

### [`PartUtility`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/PartUtility.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `ScalingScale` | `private constant` | `float` | De intensiteit van het opschalen van een onderdeel. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `ScalePart(part, scaling)` | `public static` | `Part` | Scaled het gegeven onderdeel met de gegeven scaling. De teruggegeven waarde is het product hiervan. |

### Development

Er waren problemen met het scaling algoritme goed en eerlijk te krijgen zonder bugs. Bijvoorbeeld onderdelen met hogere waardes veel te sterk konden worden.

## Part Collection

[Onderdelen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-system) moeten kunnen worden opgeslagen in een soort collectie van verschillende soorten. Hierdoor kunnen we makkelijk alle onderdelen pakken die de game bevat, precies of willekeurig. Een [`PartCollection`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/PartCollection.cs) stamt net als onderdelen ook af van de `ScriptableObject` class, waardoor we in de editor makkelijk collecties van deze onderdelen kunnen maken.

<img width="480" height="301" alt="image" src="https://github.com/user-attachments/assets/f50c282c-dcc2-4e8f-bf51-5d789606b340" />

### [`PartCollection`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/PartCollection.cs)

#### Properties

Het belangrijkste van de variabelen is de `Parts` property, wat de algemene lijst is van een `PartCollection`. Deze is `public` en zichtbaar in de editor. Daarnaast hebben we voor elke soort [`PartType`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part) een `private` lijst die gebruikt worden om elk onderdeel van de algemene lijst te sorteren via hun type.

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `ReorderTypes()` | `private` | `void` | Zet alle onderdelen in Parts in hun eigen gesorteerde lijst door type. Elke keer dat de `PartCollection` word aangepast in de editor word deze methode aangeroepen. |
| `GetPartListByType(type)` | `public` | `List<Part>` | Geeft een van de gesorteerde lijsten terug op basis van de gegeven `PartType`. |
| `GetPart(index, list)` | `public` | `Part` | Geeft een onderdeel terug op basis van hun index uit de meegegeven lijst. |
| `GetRandomPart()` | `public` | `Part` | Geeft een willekeurig onderdeel terug uit de algemene `Parts` lijst. |
| `GetPartByType(index, type)` | `public` | `Part` | Geeft het onderdeel terug op basis van hun index en type. |
| `GetRandomPartByType(index, type)` | `public` | `Part` | Geeft een willekeurig onderdeel terug op basis van de gegeven `PartType`. |

## Robot

Robots zijn een container van verschillende [onderdelen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-system) met één slot per [`PartType`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part). Een [Robot](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/Robot.cs) is een volledig eigen class om nutteloze overhead te voorkomen.

### [`Robot`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/Robot.cs)

#### Properties

Voor elk onderdeel op basis van [`PartType`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part) is er een `private` property en een public `setget`.

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `GetTotalRarity()` | `public` | `integer` | Geeft de totale rarity van alle onderdelen in de robot bij elkaar terug. |
| `GetTotalValue()` | `public` | `float` | Geeft de totale value van alle onderdelen in de robot bij elkaar terug. Gebruikt de methode [GetPartValue()](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part) van onderdelen zodat hun gezondheid benut wordt in de berekening. |

## Robot Builder

De [`RobotBuilder`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/RobotBuilder.cs) class is gebouwd om makkelijk de hele set aan onderdelen van de speler als een robot op te slaan en laden.

### [`RobotBuilder`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/RobotBuilder.cs)

#### Properties

Elke [`PartType`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part) heeft zijn eigen `private constant` key string voor de savefile en een default part object.

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `LoadRobot()` | `public` | `Robot` | Geeft een [`Robot`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/PartSystem/Robot.cs) terug bestaand uit onderdelen uit de savefile. Als er niks in de savefile staat worden de default onderdelen geladen. |
| `ChangeRobot(part)` | `public` | `void` | Verandert een onderdeel in de savefile met het gegeven onderdeel. | 

### Development

Dit is een component aangezien onderdelen als nieuwe instance gecreëerd en overschreven moeten worden, zonder instancing overschreef dit de originele `ScriptableObjects`. De [saving oplossing](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/ThirdParty/Yakapedia/PersistentData.cs) van ons project moest ook aangepast worden om [`ScriptableObjects` te laden uit de file system](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/ThirdParty/Yakapedia/PersistentData.cs#L71) door een nieuwe methode toe te voegen.

Aan het begin bestond deze class uit `static` methods maar er waren problemen met instancing vanuit statische methodes waardoor de minst overengineered optie was om het een component te maken.

# Gameplay Overige

## Money Bag

> Gemaakt en geschreven door Noah

De [`MoneyBag`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/MoneySystem/MoneyBag.cs) class heeft een aantal `static` methods. Hierdoor kunnen we van waar dan ook altijd geld geven en pakken door middel van te praten met de speler hun savefile via [`PersistentData`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/ThirdParty/Yakapedia/PersistentData.cs).

### [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#money-system)

### Visual Sheet

<img width="70%" height="auto" alt="Money" src="https://github.com/user-attachments/assets/637ea7a1-5a34-4e5c-83a6-c8bc6afbf177" />

### [`MoneyBag`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/MoneySystem/MoneyBag.cs)

Waarom de naam `MoneyBag`? Deze vraag werd aan ons voorgeschoteld, en ons antwoord: het is geen wallet omdat het geen pasjes bevat!

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `MoneyKey` | `private constant` | `string` | De key in de savefile van het geld. |
| `BaseMoneyAmount` | `private constant` | `integer` | Het standaard hoeveelheid geld van de speler als hun het spel beginnen voor de eerste keer. |
| `CurrentMoney` | `public static get` | `integer` | Het huidige aantal geld van de speler. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `Add(amount)` | `public static` | `void` | Voegt het `amount` toe aan het huidige hoeveelheid geld van de speler. |
| `HasEnough(checkSum)` | `public static` | `bool` | Of de speler zijn geld hetzelfde of meer dan de `checkSum` is. |
| `Remove(amount)` | `public static` | `void` | Haalt het `amount` van de speler hun geld af. |

## Arena Camera

> Gemaakt en geschreven door Ferron

De arena camera zorgt voor dynamische poses iedere keer als de speler aanvalt, door de camera naar een willekeurig punt in een lijst de lerpen, dit geeft ook meer impact aan de acties van de speler

<img width="400" height="406" alt="ezgif-2c9a8234f8586dde" src="https://github.com/user-attachments/assets/dd9a6dd6-4910-47cd-ac6f-8d1f46d9a16b" />

### Visual Sheet
<img width="640" height="360" alt="2026_05_21_117_Kleki" src="https://github.com/user-attachments/assets/75e34818-25d1-4473-8575-c7c650d470cb" />

### [`ArenaCamera`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Framework/ArenaCamera.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `camera` | `private` | `Transform` | De camera die van positie en rotatie wordt veranderd |
| `cameraPositions` | `private` | `List<Transform>` | Alle Transforms waar de camera naartoe kan tweenen |
| `_lastIndex` | `private` | `int` | De laatst gebruikte index van de lijst van positites, om repetitie te voorkomen |
| `_moveTween` | `private` | `ITween` | De tween van het bewegen van de camera, om jitter te voorkomen wordt deze tween gekilled als er een nieuwe wordt gestart |
| `_rotateTween` | `private` | `ITween` | De tween van het roteren van de camera, om jitter te voorkomen wordt deze tween gekilled als er een nieuwe wordt gestart |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `SetRandomPosition()` | `public` | `void` | Tweened de camera naar een willekeurige positie uit de lijst van `cameraPositions` |

# Rank Systeem
> Gemaakt en geschreven door Teffer

Het rank systeem regelt de progressie van de speler in Bits & Bots. De speler verdient XP door matches te winnen en verliest XP bij een verlies. Zodra de XP de threshold bereikt gaat de speler een rank omhoog, en als de XP op 0 valt gaat de speler een rank omlaag. Net als [`MoneyBag`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/MoneySystem/MoneyBag.cs) praat het systeem direct met [`PersistentData`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/ThirdParty/Yakapedia/PersistentData.cs) zodat de rank en XP bewaard blijven tussen sessies.

De rank schaal is oneindig, er is geen maximum rank. Wel is er een floor van rank 0. Naarmate de rank hoger wordt krijgt de speler iets minder XP per overwinning door de `XpDecayPerRank`, dit zorgt voor een subtiele moeilijkheidstoename zonder een harde muur.

Het systeem wordt aangeroepen vanuit [`WinLoseArena`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Framework/WinLoseArena.cs) zodra de battle bar vol is.

## [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#rank-system)

## Visual Sheet

<img width="70%" height="auto" alt="Parts" src="https://github.com/user-attachments/assets/e1a60d20-87e3-49a6-a5c2-d7792c341776" />

## Balancing

| Constante | Waarde | Uitleg |
| --- | --- | --- |
| `XpThreshold` | 100 | XP nodig om te ranken |
| `BaseXpGain` | 25 | XP per overwinning |
| `XpLoss` | 15 | XP verlies per verlies |
| `XpDecayPerRank` | 0.025f | XP afname per rank |

| Rank | XP per win | Wins nodig |
| --- | --- | --- |
| 0 | 25 | 4 |
| 2 | 24 | 5 |
| 8 | 20 | 5 |
| 16 | 18 | 6 |
| 32 | 12 | 9 |
| 40 | 10 | 10 |

### [`RankSystem`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/RankSystem/RankSystem.cs)
#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `RankKey` | `private constant` | `string` | De key in de savefile voor de rank waarde |
| `XpKey` | `private constant` | `string` | De key in de savefile voor de XP waarde |
| `BaseRank` | `public constant` | `integer` | De standaard rank bij een nieuw spel |
| `XpThreshold` | `public constant` | `integer` | XP nodig om een rank omhoog te gaan |
| `BaseXpGain` | `public constant` | `integer` | Basis XP per overwinning |
| `XpLoss` | `public constant` | `integer` | XP verlies per verlies |
| `XpDecayPerRank` | `public constant` | `float` | Hoeveel de XP gain afneemt per rank |
| `CurrentRank` | `public static get` | `integer` | De huidige rank van de speler uit de savefile |
| `CurrentXp` | `public static get` | `integer` | De huidige XP van de speler uit de savefile |
| `XpGain` | `private static get` | `integer` | Berekende XP gain op basis van rank en decay. Nooit lager dan 1 |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `RankUp(plusRank)` | `public static` | `void` | Verhoogt de rank met `plusRank` (standaard 1) |
| `RankDown(minRank)` | `public static` | `void` | Verlaagt de rank met `minRank` (standaard 1), geclamped op `BaseRank` als floor |
| `Win()` | `public static` | `void` | Voegt XP toe. Bij threshold wordt `RankUp()` aangeroepen en XP gereset naar 0 |
| `Loss()` | `public static` | `void` | Trekt XP af. Bij 0 of lager wordt `RankDown()` aangeroepen en XP gereset naar 0 |
| `ResetRank()` | `public static` | `void` | Reset rank en XP naar 0. Bedoeld voor testen of new game |

### [`RankBar`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Core/RankSystem/RankBar.cs)

De `RankBar` class zit op een `Slider` component en toont de huidige XP voortgang en rank via twee `TextMeshProUGUI` velden.

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `rankText` | `private` | `TextMeshProUGUI` | Toont de huidige rank als tekst |
| `xpText` | `private` | `TextMeshProUGUI` | Toont de huidige XP en threshold als tekst |
| `_slider` | `private` | `Slider` | De `Slider` component die de XP voortgang toont |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `Start()` | `private` | `void` | Haalt de `Slider` op, stelt min/max in en roept `UpdateBar()` aan |
| `UpdateBar()` | `public` | `void` | Updatet de slider waarde, rank tekst en XP tekst op basis van `RankSystem` |

### Development

**XP Decay in plaats van threshold scaling**
Eerst was het idee om de XP threshold te verhogen per rank. Dit is veranderd naar een decay op de XP gain zelf via `XpDecayPerRank`. Dit voelt natuurlijker aan voor een casual mobile game omdat de speler geen harde muur tegenkomt maar de progressie subtiel langzamer wordt.

**Constanten van `private` naar `public`**
De balancing constanten zijn `public` gemaakt zodat andere scripts zoals `RankBar` deze kunnen uitlezen zonder hardcoded waarden te dupliceren.

**`RankUp` / `RankDown` parameters toegevoegd**
Beide methods hebben een optionele `int` parameter gekregen zodat je in de toekomst meerdere ranks tegelijk kunt aanpassen indien gewenst.

# UI Baseclasses

> Gemaakt en geschreven door Noah

## Base Menu

De [`BaseMenu`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/BaseMenu.cs) class is ontworpen om als het hoofd object van een menu te dienen. Hiermee kun je het menu in zijn geheel vervagen om het te verstoppen of te laten zien via een simpele method.

### [`BaseMenu`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/BaseMenu.cs)
#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `startInactive` | `private` | `bool` | Of de menu op start van de scene uit moet staan. |
| `fadeTime` | `private` | `float` | Hoe lang het vervagen van het menu moet duren. |
| `fadeEase` | `private` | `EaseType` | De easing van het vervagen. |
| `FadeComplete` | `public` | `UnityEvent<bool>` | Het `UnityEvent` als het vervagen klaar is. De bool geeft mee of het weg of in vaagt. |
| `OnShow` | `public` | `UnityEvent` | Het `UnityEvent` als het menu verschijnt. |
| `OnHide` | `public` | `UnityEvent` | Het `UnityEvent` als het menu verstopt is. |
| `_canvasGroup` | `private` | `CanvasGroup` | Het `CanvasGroup` component dat gebruikt wordt om het gehele menu te vervagen. |
| `_isTransitioning` | `private` | `bool` | `true` tijdens het vagen van het menu. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `ShowMenu()` | `public` | `void` | Vaagt het menu in om het te laten zien. |
| `HideMenu()` | `public` | `void` | Vervaagt het menu om het te verstoppen. |
| `FadeMenu()` | `private` | `IEnumerator` | Een coroutine om het menu te vervagen op basis van de gegeven bool `fadeOut`. |

### Development

In de [oude versie](https://github.com/TimothyKuijper/bits-and-bots/blob/eab0a8a60c15609a0ad5cb97ed528e03c2f462e2/Assets/Scripts/UI/BaseMenu.cs) van de class tijdens productie gebruikte we `SetActive()` om het menu uit te zetten en `for` loops om elementen te vervagen. Dit creëerde meerdere race conditions voor menu's die afstamde van `BaseMenu` oftewel de methode was niet erg consistent. Bijvoorbeeld:

* Menu's met icons die van kleur veranderen moesten dit altijd doen **voor** `ShowMenu()`. Dit gaf moeilijkheden met development.
* Objecten die niet actief zijn roepen geen `Awake()` en `Start()` af op hun normale order in onze testing (het ligt iets dieper maar we houden het even kort). Dit creëerde problemen met execution orders enzovoort tijdens development.
* Er moesten een aantal methods gemaakt worden voor deze methode, wat meer tijd koste- helaas was het al te laat.

In onze oplossing gebruiken we het `CanvasGroup` component, waarmee we makkelijk het alpha waarde van het gehele menu kunnen aanpassen met `_canvasGroup.alpha` en elementen niet werkende stellen zonder ze volledig uit te zetten met `_canvasGroup.interactable`.

## Scene Button

Een [`SceneButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/SceneButton.cs) is een button die gebruikt maakt van de standaard `Button` class van Unity om met de [`TransitionPlayer`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Utility/Transitioning/TransitionPlayer.cs) van scene te wisselen wanneer het geklikt/ getapt wordt.

<img width="284" height="503" alt="20260513-0757-07 6246186" src="https://github.com/user-attachments/assets/c3726946-a16a-48dd-9af5-04c145986647" />

### [`SceneButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/SceneButton.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `transitionPlayer` | `private` | `TransitionPlayer` | De gebruikte [`TransitionPlayer`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Utility/Transitioning/TransitionPlayer.cs) om van scene te wisselen. |
| `sceneString` | `private` | `string` | `string` van de scene waar naartoe gewisseld word. _Als_ deze value leeg is, word `sceneIndex` gebruikt. |
| `sceneIndex` | `private` | `integer` | `integer` van de scene waar naartoe gewisseld word. |

## Segment Slider

Een class die gebruikt maakt van `Slider` om een bar (voor bijvoorbeeld een health-bar) te creëren die uit segmenten bestaat op basis van zijn `maxValue`. Handig om `integer` waardes duidelijk te maken aan de speler.

<img width="436" height="280" alt="image" src="https://github.com/user-attachments/assets/cc5c411b-c19b-45ad-abc1-ddc6d9ab99f5" />

### [`SegmentSlider`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/SegmentSlider.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `fillImage` | `private` | `Image` | De texture van de bar die door **2** segmenten gedeeld word. |
| `_slider` | `private` | `Slider` | `Slider` die gebruikt word voor de bar. |
| `_rectTransform` | `private` | `RectTransform` | Het `RectTransform` componnent van de gehele `Slider`. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `SetSegments()` | `public` | `void` | Gebruikt de `fillImage` om de `Slider` zijn texture correct te zetten en delen op basis van de max waarde. Word ook aangeroepen telkens als de waarde van de `Slider` verandert; als de `maxValue` aangepast wordt en `value` ligt daarboven schalen we de texture automatisch hierdoor. |

### Waarom geen shader?

Shaders draaien op de GPU en worden bijna constant gedraaid. Dit is gewoon een manier om het systeem te versimpelen. Dit script kan altijd in de toekomst nog makkelijk aangepast worden om ook eventueel shader overlays toe te voegen en textures met meer segmenten te ondersteunen.

## World Button

[`WorldButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/WorldButton.cs) is een class die ons toe staat om zelf afstammende knoppen te bouwen die bestaan in world space, **zonder** de overhead die de normale Unity `Button` class toevoegt zoals `RectTransform`. _Het is wel belangrijk_ om te onthouden dat je een `PhysicsRaycast` component aan de camera **moet** toevoegen om deze knoppen te laten werken.

### [`WorldButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/WorldButton.cs)

`WorldButton` gebruikt de `IPointerDownHandler` interface om als knop te werken.

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `OnPressed` | `public` | `UnityEvent` | Word aangeroepen wanneer de knop is ingedrukt. |
| `CanBePressed` | `public` | `bool` | Of de knop ingedrukt kan worden. |

# Garage Scene

> Gemaakt en geschreven door Noah

## [Technisch Ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#garage-main-menu)

## Visual Sheet

<img width="70%" height="auto" alt="GarageScene" src="https://github.com/user-attachments/assets/5c8db01e-33cd-4032-a0d2-989ab83c66cf" />

## Menu Camera Pathing

In het menu navigeren we de camera naar een nieuwe plek als we op bepaalde knoppen drukken, hiervoor is de [`MenuCameraPathing`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/MenuCameraPathing.cs) class ontworpen. We gebruiken hiervoor een gewone lijst van `Transform`s en navigeren via het [`Yautl`](https://github.com/TimothyKuijper/bits-and-bots/tree/main/Assets/ThirdParty/Yautl) tween systeem hiertussen. Aangezien menu's uit en aan moeten gaan op basis van waar de camera is kunnen deze mee gegeven worden.

<img width="283" height="504" alt="20260518-1145-15 8194339" src="https://github.com/user-attachments/assets/fc4f8826-ccc7-413e-abe4-65c5c3743097" />

### [`MenuCameraPathing`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/MenuCameraPathing.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `pathPoints` | `private` | `List<Transform>` | De `Transforms` waartussen de camera beweegt. |
| `speed` | `private` | `float` | Snelheid waarmee de camera beweegt. |
| `easeType` | `private` | `EaseType` | Easing op het bewegen van de camera. |
| `startAtFirst` | `private` | `bool` | Of de camera op de plek van de eerste `Transform` in de lijst begint. |
| `_isTransitioning` | `private` | `bool` | Of de camera momenteel in een transitie beweging zit. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `MoveToPosition(transIndex, starterMenu, endMenu)` | `private` | `void` | Beweegt de camera naar de meegegeven index van die `Transform`. Roept `HideMenu()` op [`BaseMenu`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#base-menu) `starterMenu` en `ShowMenu()` op `endMenu` wanneer de transitie klaar is. |

### Waarom Transforms?

Het is makkelijker om snel mee te werken en heeft uit zichzelf al zichtbare elementen in de editor. Het houd de code ook simpel en vrij om eventueel later een eigen pad systeem te implementeren. We besparen tijd met het gewoon _KISS_ (_Keep It Simple Stupid_) te houden.

## Menu Transfer Button

De [`MenuTransferButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/MenuTransferButton.cs) class zorgt ervoor dat als we op deze knoppen drukken we gebruik maken van de gegeven [`MenuCameraPathing`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#menu-camera-pad) om tussen [`BaseMenu`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#base-menu)s te navigeren.

### [`MenuTransferButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/MenuTransferButton.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `menuCameraPath` | `private` | `MenuCameraPathing` | De [`MenuCameraPathing`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#menu-camera-pad) die gebruikt wordt om te veranderen van menu. |
| `cameraPoint` | `private` | `integer` | Index van het volgende punt van `menuCameraPath`. |
| `myMenu` | `private` | `BaseMenu` | Het menu dat gesloten wordt. |
| `nextMenu` | `private` | `BaseMenu` | Het menu dat geopend wordt. |

## Menu's

Alle menu's zijn afgestamd van de [`BaseMenu`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#base-menu) class om makkelijk tussen ze te wisselen. Aangezien het begin menu niet verschillende werkende elementen nodig heeft is deze zelf een `BaseMenu`.

Menu's zijn in een soort _OOP_ (Object Oriented Programming) manier ontwikkelt, dit is om menu's centraal op te bouwen. Het maakt het ook makkelijker om snel ze aan te passen op basis van hun huidige staat en creëert een schone scene.

### Part Screen

[`PartScreen`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartsScreen.cs) is de class die de bulk van het [onderdelen scherm](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#onderdelen-scherm) aanstuurt. Het is ook de bemiddelaar tussen [`PartButton`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-button)s in de scene en de [`PartManageScreen`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-manage-screen) om onderdelen te laten zien.

#### [`PartScreen`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartsScreen.cs)

##### Properties
Alle properties van de `PartScreen` class wijzen naar verschillende objecten en een aantal settings voor de backpanel en terug knop. Elke is `private`.

##### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `OpenPart(partType)` | `public` | `void` | Roept `ShowPart(partType)` aan op [`PartManageScreen`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-manage-screen). |
| `ComparePart(part)` | `public` | `void` | Roept `ShowComparePart(part)` aan op [`PartManageScreen`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-manage-screen). |
| `UpdateBackPanel(show)` | `public` | `void` | Vervaagt of vaagt de `backPanel` van het menu. |
| `UpdateBackButton(show)` | `public` | `void` | Vervaagt of vaagt de `backButton` van het menu. |
| `SetPartButtons(active)` | `public` | `void` | Zet [`CanBePressed`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#properties-12) op basis van `active` op alle [`PartButton`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-button)s in de lijst `partButtons`. |
| `UpdateMoney()` | `public` | `void` | Zet de text van `moneyLabel` naar `CurrentMoney` in [`MoneyBag`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#money-bag). |

### Part Manage Screen

[`PartManageScreen`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartManageScreen.cs) is de class die de bulk van het [onderdelen management scherm](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#onderdelen-management-scherm) aanstuurt.

#### [`PartManageScreen`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartManageScreen.cs)

##### Properties
Bijna alle properties van de `PartManageScreen` class wijzen naar verschillende objecten en een aantal settings nodig om een kaart waar alles van een [`Part`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-objects) op staat te maken. Elke is `private`.

| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `rarityRepairCost` | `private` | `integer` | Hoeveel geld het repareren van een onderdeel kost per [`rarity`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#properties-3). |
| `rarityCost` | `private` | `integer` | Hoeveel geld het kopen van een onderdeel kost per [`rarity`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#properties-3). |

##### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `ShowPart(partType)` | `public` | `void` | Creëert een kaart van een `Part` van het huidige onderdeel uit de savefile met `LoadPart(partType)`. Zet ook de logica van de `purchaseButton`. |
| `ShowComparePart(part)` | `public` | `void` | Creëert een kaart van de gegeven `Part` en vergelijkt deze met de huidige doormiddel van `LoadPart(partType)`. Zet ook de logica van de `purchaseButton`. |
| `LoadPart(partType)` | `private` | `Part` | Gebruikt [`RobotBuilder`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#robot-builder) om een onderdeel van de gegeven [`PartType`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#properties-3) te pakken uit de savefile. |

## Part Button

De [`PartButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartButton.cs) is de knop die zorgt dat [`PartScreen`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartButton.cs) [`OpenPart(partType)`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartsScreen.cs#L47) roept om de speler hun onderdeel van het gegeven type te laten zien. Hier zit ook physics op doormiddel van een `SpringJoint` voor wat meer van een druk effect.

<img width="280" height="500" alt="20260518-1139-35 1520198" src="https://github.com/user-attachments/assets/32a10c00-4998-47ce-ab75-3fdc807f8164" />

### [`PartButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartButton.cs)

De `PartButton` class stamt af van de [`WorldButton`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#world-button) class zodat het werkt in 3D worldspace zonder `RectTransform` overhead.

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `partType` | `private` | `PartType` | De [`PartType`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#properties-3) van het onderdeel dat geopend wordt als de knop ingedrukt is. |
| `forceMode` | `private` | `ForceMode` | `ForceMode` van de kracht die op de knop komt als deze ingedrukt wordt. |
| `force` | `private` | `Vector3` | `Vector3` kracht die op de knop komt. |
| `offset` | `private` | `Vector3` | Offset van de knop zijn `SpringJoint`. |
| `spring` | `private` | `float` | Hoe _springy_ de knop is.
| `damper` | `private` | `float` | Damping van de `force` op de knop. |
| `minDistance` | `private` | `float` | De minimale afstand van de knop zijn positie na indrukken. |
| `maxDistance` | `private` | `float` | De maximale afstand van de knop zijn positie na indrukken. |
| `tolerance` | `private` | `float` | Hoe elastiek de knop is. |
| `springColor` | `private` | `Color` | Kleur van de knop zijn debug element waar de `SpringJoint` is. |
| `springSize` | `private` | `float` | Hoe groot de knop zijn debug element van de `SpringJoint` is. |
| `OffsetPosition` | `public get` | `Vector3` | Geeft de knop zijn positie + `offset` terug. Dit is om herhaling van onnodige `var`s te voorkomen. |
| `SpringSuffix` | `private constant` | `string` | Wordt aan het einde van de gemaakte `SpringJoint` zijn naam gezet. |
| `_origin` | `private` | `Vector3` | Originele wereld positie van de knop aan de start van de scene. |
| `_rigidBody` | `private` | `RigidBody` | De `RigidBody` component van de knop waar de `force` op beoefend wordt. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `SetupSpring()` | `private` | `void` | Maakt een nieuwe `SpringJoint` in de scene aan waar de knop zijn `_rigidBody` aan zal gekoppeld worden. |
| `SetPartMenu(partMenu)` | `public` | `void` | Zorgt ervoor dat als de knop ingedrukt wordt het `OpenPart(partType)` op de gegeven [`partScreen`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-screen) roept en zijn `partType` hierin meegeeft. |

### Waarom een SpringJoint maken tijdens runtime?

Dit is om alle setup van `SpringJoint`s in de scene te voorkomen als je een `PartButton` bouwt in de editor.

## Part Roll Button

De [`PartRollButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartRollButton.cs) is een knop waar als op gedrukt wordt een willekeurig onderdeel pakt uit de gegeven [`PartCollection`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-collection) en deze geeft aan [`PartScreen`](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-screen) om te laten zien.

<img width="283" height="503" alt="20260518-1141-07 9320524" src="https://github.com/user-attachments/assets/dcc0e877-4ae8-4357-be45-0e85e7c22933" />

### [`PartRollButton`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartRollButton.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `cost` | `private` | `integer` | Hoe veel geld het rollen voor een nieuw onderdeel kost. |
| `partCollection` | `private` | `PartCollection` | De `PartCollection` waar een willekeurig onderdeel uit gepakt wordt. |
| `partScreen` | `private` | `PartScreen` | De `PartScreen` waar [`ComparePart(part)`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/UI/GarageScene/PartsScreen.cs#L54) op geroepen word. |
| `OnEnough` | `public` | `UnityEvent` | Invoked wanneer de speler genoeg geld heeft. |
| `OnNotEnough` | `public` | `UnityEvent` | Invoked wanneer de speler **niet** genoeg geld heeft. |

# Transition Player

> Gemaakt en geschreven door Noah

De [`TransitionPlayer`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Utility/Transitioning/TransitionPlayer.cs) is een class gemaakt om [`Wiper`](https://github.com/TimothyKuijper/bits-and-bots/tree/main/Assets/ThirdParty/Wiper) (een thirdparty systeem) te gebruiken om van scene te wisselen wanneer de transitie klaar is na het starten ervan. Het is ook handig om input uit te zetten terwijl het van scene wisselt.

### [`TransitionPlayer`](https://github.com/TimothyKuijper/bits-and-bots/blob/main/Assets/Scripts/Utility/Transitioning/TransitionPlayer.cs)

#### Properties
| Variabel | Toegang | Type | Beschrijving |
| --- | --- | --- | --- |
| `_eventSystem` | `private` | `EventSystem` | Het `EventSystem` in de scene. Wordt benut om menu input uit te zetten tijdens het wisselen van scene.
| `_transition` | `private` | `Transition` | De `Wiper` transition object in de scene. |

#### Methods
| Method | Toegang | Return | Beschrijving |
| --- | --- | --- | --- |
| `TransitionToScene(nextScene)` | `public` | `void` | Kan aangeroepen worden om van scene te wisselen. Kan een `string` _of_ `integer` nemen. |

# Match 3

> Gemaakt en geschreven door Timothy

Dit systeem is ontwikkeld met het doel om een werkende match-3 mechanic te bouwen waarbij spelers objecten kunnen swipen en matches van 3 of meer kunnen maken.

De code bestaat uit drie hoofdcomponenten:

* Grid generatie (`GridData`)
* Input & swapping (`IconSwitcher`)
* Refill systeem (`RefillGrid`)

---

### Overzicht van het systeem

Het systeem werkt volgens deze flow:

1. Grid wordt gegenereerd met random icons
2. Speler swipet een icon
3. Het systeem bepaalt de swipe richting
4. Twee icons worden gewisseld
5. Match controle wordt uitgevoerd
6. Bij een geldige match:

   * Icons worden verwijderd
   * Event wordt aangeroepen
   * Grid wordt opnieuw gevuld

---

## Datastructuren

### Icon Struct

De `Icon` struct bevat alle runtime data van een grid element.

```csharp
public struct Icon
{
    public IconData data;
    public Vector2 pos;
    public GameObject GO;
}
```

### Verantwoordelijkheden

* Opslaan van icon type
* Opslaan van grid positie
* Referentie naar het GameObject

---

## IconData Class

```csharp
[System.Serializable]
public class IconData
{
    public string id;
    public GameObject prefab;
}
```

### Verantwoordelijkheden

* Bevat prefab data
* Bevat unieke identifier

---

## Grid Systeem (`GridData`)

### Verantwoordelijkheid

De `GridData` class beheert:

* Het grid
* Het spawnen van icons
* Het positioneren van icons
* Het opnieuw vullen van lege plekken

---

### BuildGrid()

De functie `BuildGrid()` vult alle lege plekken in de grid.

```csharp
for (int y = 0; y < height; y++)
{
    for (int x = 0; x < width; x++)
    {
        var randomData = icons[Random.Range(0, icons.Count)];
        grid[x, y] = new Icon();
        grid[x, y].data = randomData;
        grid[x, y].pos = new Vector2(x, y);
    }
}
```

### Werking

1. Loopt door alle grid posities
2. Kiest random icon data
3. Maakt een nieuw icon object
4. Positioneert het icon
5. Spawned prefab in de scene

---

## Input & Swapping (`IconSwitcher`)

### Verantwoordelijkheid

Deze class beheert:

* Input detectie
* Swipe richtingen
* Swapping van icons
* Match detectie

---

### Swipe Detectie

```csharp
private void CheckSwapDirection()
{
    var delta = Input.mousePosition - initPos;

    if (Mathf.Abs(delta.x) > Mathf.Abs(delta.y))
    {
        if (delta.x > 0)
        {
            direction = Directions.Right;
        }
        else
        {
            direction = Directions.Left;
        }
    }
}
```

### Werking

* Vergelijkt horizontale en verticale beweging
* Grootste verschil bepaalt swipe richting

---

## Match Detectie

### Breadth First Search (BFS)

Het systeem gebruikt een BFS algoritme om matches te vinden.

```csharp
while (toCheck.Count > 0)
{
    var temp = toCheck.Dequeue();
    var neighbours = CheckNeighbours((int)temp.pos.x, (int)temp.pos.y);

    foreach (var neighbour in neighbours)
    {
        if (neighbour.data == targetData)
        {
            match.Add(neighbour);
            toCheck.Enqueue(neighbour);
        }
    }
}
```

### Waarom BFS?

Voordelen:

* Ondersteunt complexe vormen
* Flexibel systeem
* Goed uitbreidbaar
* Geen harde lineaire checks nodig

---

## Refill Systeem (`RefillGrid`)

### Verantwoordelijkheid

Het refill systeem:

* Detecteert lege plekken
* Laat icons naar beneden vallen
* Vult lege plekken opnieuw op

---

## Refill Logica

```csharp
while (populated.Count != 0)
{
    var icon = populated.Dequeue();
    icon.pos = new Vector2(x, itteration);
    gridData.grid[x, itteration] = icon;
    itteration++;
}
```

### Werking

1. Verzamelt bestaande icons
2. Leegt de kolom
3. Plaatst icons opnieuw onderaan
4. Nieuwe icons worden gespawned

---

### Events

Het systeem gebruikt Unity Events.

```csharp
public static UnityEvent<int> onMatchMade = new();
```

* Losse koppeling tussen systemen
* Makkelijk uitbreidbaar
* Andere systemen kunnen luisteren naar matches

---

## Animaties

Voor animaties wordt de **Yautl Tween Library** gebruikt.

```csharp
transform.MoveTo(targetPosition, 1, EaseType.InCubic);
```