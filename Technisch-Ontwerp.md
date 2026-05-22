# Garage (Main Menu)
> Geschreven door Noah

## [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#garage-scene)

## Start Scherm

Het start scherm is altijd het start punt van de speler als hun de game openen of terug komen na een gevecht. Hier kun je weer een gevecht starten, je robot aanpassen of wat opties veranderen.

<img width="250" height="450" alt="image" src="https://github.com/user-attachments/assets/38220468-be37-4545-b818-104e79a7d53f" />

### Feedback

Tijdens het ontwerpen van het menu kregen we feedback dat alles veel comfortabeler zou zijn als het geflipt was. Dit zorgt ervoor dat je rechter duim veel makkelijker de knoppen kan indrukken. Hierdoor zorgde we ook bij toekomstige design keuzes kozen om alles aan de rechterkant of in het midden te zetten, *tenzij* het een knop is om terug te gaan of om opties te openen om mistaps te voorkomen.

## Onderdelen Scherm

Als de speler op de "Build" knop in het [start scherm](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#start-scherm) drukt verandert het menu naar het onderdelen scherm. Hier kan een speler hun onderdelen managen. De speler kan nieuwe onderdelen krijgen door op de "Roll" knop te drukken (als zij genoeg [geld](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#money-system) hiervoor hebben), hun geld zien en door op de middelste elementen te drukken gaan naar het [manage scherm](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#onderdelen-management-scherm) van een onderdeel.

<img width="250" height="450" alt="image" src="https://github.com/user-attachments/assets/ba3f63ca-c4b3-44e8-9aa1-7ef5f038a67b" />

## Onderdelen Management Scherm

Wanneer de speler op een onderdeel drukt zal de speler dit scherm zien. Hier kunnen zij de statistieken van hun onderdeel zien en besluiten om het te repareren.

<img width="250" height="450" alt="image" src="https://github.com/user-attachments/assets/7640be5d-680b-4e69-bbe3-9777e7293b1e" />

In het geval dat een speler rolt voor een nieuw onderdeel met [geld](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#money-system) zult ditzelfde scherm opduiken maar dan met het verschil tussen het huidige onderdeel van de speler en het nieuwe onderdeel. De knop waarmee je normaal repareert zijn context verandert naar het kopen van het nieuwe onderdeel.

<img width="250" height="450" alt="image" src="https://github.com/user-attachments/assets/566528ba-e850-411c-b8a4-c4b5a6aba967" />

### Rolling System In Plaats Van Match 3

Het originele plan was om de speler willekeurige onderdelen te laten krijgen door Match 3 te spelen; alsof ze in een vuilnisbuit graven voor nieuwe onderdelen. Helaas was dit geschrapt door hoe laat het match 3 system af was. 

### Feedback

Origineel was de healthbar van onderdelen een herhaalde texture, waardoor het geen definitieve lengte had. Je zag het verschil via kleuren in de bar. Dit vonden sommigen moeilijk te lezen dus het werd vervangen met een bar die in segmenten gezet word en gepropt in de lengte van het element, samen met cijfer elementen die het verschil laten zien tussen het oude en het nieuwe onderdeel.

## Visual Sheet

<img width="70%" height="auto" alt="GarageScene" src="https://github.com/user-attachments/assets/5c8db01e-33cd-4032-a0d2-989ab83c66cf" />

# Part System

> Geschreven door Noah

Het onderdelen systeem is verantwoordelijk om de speler te verbeteren buiten hun ervaring. Dit zorgt ervoor dat de spelers altijd betere onderdelen zullen halen om bijvoorbeeld een grotere voorsprong te hebben op vijanden _of_ meer zekerheid hebben van hun kracht op lange termijn.

## [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#part-system)

## Verschillende Onderdelen

Er zijn **5** verschillende soorten onderdelen, wat vast staat aan **5** onderdelen waar de robot van de speler uit bestaat. Elk heeft dezelfde soort statistieken maar kan verschillen met anderen in zijn klas.

* Hoofd
* Lichaam
* Wapen
* Beweging Module
* CPU

## Statistieken

Elk onderdeel heeft een:

* _Naam & Kleur_ - Onbelangrijk voor gameplay. Onderscheid onderdelen van elkaar.
* _Rarity_ - Hoe duur is een onderdeel om te kopen en onderhouden?
* _Value_ - Hoe veel schade doet dit onderdeel?
* _Gezondheid_ - Is mijn onderdeel kapot of niet?
* _Break Modifier_ - Als mijn onderdeel kapot is, doe * dit de value (Dit is **niet** zichtbaar voor spelers)

Zie [hier](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#onderdelen-management-scherm) voor een beeld van hoe een onderdeel in het menu eruitziet.

## Onderdeel Gezondheid

Als een onderdeel niet meer genoeg gezondheid heeft, is deze kapot. Het kan nog gerepareerd worden maar dit kost [geld](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#money-system) op basis van hoe hoog de [rarity](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#statistieken) van een onderdeel is. 

Als je een onderdeel repareert wordt zijn gezondheid volledig herstelt.

Als een onderdeel kapot is kan deze slechter of beter worden op basis van de _break modifier_ stat. De reden waarom een onderdeel zijn break modifier nooit laten zien wordt is puur zodat spelers verrast kunnen worden of moeten leren welk onderdeel wat kan.

## Visual Sheet

<img width="70%" height="auto" alt="Parts" src="https://github.com/user-attachments/assets/e0b6dda2-a8b4-4caa-9afd-c255fd608b58" />

## Nieuwe Onderdelen

Als je een nieuw onderdeel koopt met [geld](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#money-system) word het huidige onderdeel van datzelfde type **vervangen**. Nieuwe onderdelen worden geschaald op de huidige [rang]() van de speler.

# Rank System

> Geschreven door Teffer

## [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#rank-systeem)

## Rank Up en Rank Down

Als de speler wint krijgt deze XP, en als deze een bepaalde threshold bereikt gaat de speler hun rang omhoog. Als de speler verliest kan uiteindelijk deze rang ook omlaag gaan.

## Visual Sheet

<img width="70%" height="auto" alt="Parts" src="https://github.com/user-attachments/assets/e1a60d20-87e3-49a6-a5c2-d7792c341776" />

# Money System

> Geschreven door Noah

## [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#money-bag)

## Hoe krijg je geld?

Geld wordt verkregen door middel van winnen. Als je een [gevecht](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp/#arena-fight-scene) wint krijg je geld.

## Wat kan ik met geld doen?

Met geld kun je voor nieuwe onderdelen [rollen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp/#onderdelen-scherm) en daarna [kopen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#nieuwe-onderdelen) of huidige [repareren](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#onderdeel-gezondheid).

## Visual Sheet

<img width="70%" height="auto" alt="Money" src="https://github.com/user-attachments/assets/637ea7a1-5a34-4e5c-83a6-c8bc6afbf177" />

# Arena (Fight Scene)
> Geschreven door Noah

## Battle Bar

### Basis
De battle bar is de **core** van het combat systeem. Het bepaalt hoe ver een gevecht is, en of de speler [wint of verliest](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#winnen-en-verliezen) op basis van welk einde van de bar bereikt wordt. 

<img width="456" height="146" alt="image" src="https://github.com/user-attachments/assets/c1b6483c-a046-4d12-96a5-547df32e75ac" />

#### [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#battle-bar)

### Tick System

Tijdens een gevecht geeft de vijand pushback. Dit is doormiddel van het tick system. Zie ticks als een soort beat, waar elke tick het een aantal seconden wacht tot de volgende. Voorbeeld van een tick-patroon:

tick (1 seconden) > tick (.4 seconden) > tick (2 seconden) > tick (.1 seconden)

<img width="366" height="436" alt="579105169-1154af3a-c622-4822-befe-306bf88d111e" src="https://github.com/user-attachments/assets/7b1b8d10-0991-41ab-80d3-9750ca1fa027" />

Hierdoor wordt de speler niet te snel overweldigd door een constante force.

<img width="50%" height="auto" alt="20260520-1336-45 4931170" src="https://github.com/user-attachments/assets/4f2875c8-eb54-451c-883d-0b8e64053bbf" />

#### [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#tick-systeem)

## Match 3

De match 3 is **hoe** de speler terug vecht om de [battle bar](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#battle-bar) te duwen naar de tegenstander hun kant. Wanneer de speler een match van 3 of meer zelfde icons krijgt duwt de speler de bar terug op basis van hoeveel schade alle [onderdelen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#part-system) bij elkaar doen.

<img width="50%" height="auto" alt="20260520-1342-07 8917050" src="https://github.com/user-attachments/assets/622b4d15-65de-46d2-b9bb-aec7d36b6112" />

### Visual Sheet
<img width="640" height="360" alt="2026_05_22_0n7_Kleki" src="https://github.com/user-attachments/assets/8bb7e44e-9635-4042-bfc2-c5743a6230a5" />

### [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#match-3)

## Winnen en Verliezen

De **waarom** voor het terug duwen van de bar naar de tegenstander hun kant is om te winnen uiteindelijk. Als je wint krijg je [geld](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp/#money-system) voor nieuwe en huidige onderdelen en [rang]() om over het algemeen verder te komen.

<img width="500" height="446" alt="image" src="https://github.com/user-attachments/assets/441d757d-cb85-42d6-ad96-3093edf651ba" />

Als de bar de speler hun kant bereikt, verliest de speler rang en verkrijgt **geen** geld.

<img width="453" height="445" alt="image" src="https://github.com/user-attachments/assets/c2fe4385-be67-42d4-ace0-69ffea574f79" />

### [Code](https://github.com/TimothyKuijper/bits-and-bots/wiki/Code-Documentation#winnen-en-verliezen)

## Gevecht

Bovenaan het scherm zie je het gevecht uitspelen, dit geeft wat context aan wat je doet. Als je een match maakt speelt de speler hun robot een animatie af en verandert de camera angle. Zie [hier](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#match-3) voor een voorbeeld.