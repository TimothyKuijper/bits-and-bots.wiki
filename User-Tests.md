# Hoe testen wij?
Wij testen door blind de speler het spel te laten spelen, alle feedback (en ook zeker wat leuke comments) die een speler heeft wordt genoteerd, nadat de speler denkt klaar te zijn stellen wij een paar open vragen over mogelijke verbeterpunten van de game.

# Sprint 1

## User 1 - Ramses

Bekijk de footage op [YouTube](https://www.youtube.com/watch?v=ZKxpBq7oFtw)

### Feedback

- "Waarom is het logo half ingekleurd?"
- "En dan hebben we hier settings [*klik* *klik* *klik*]... Dat doet niks"
- "That looks really cool, that looks less cool" [Build menu en de part inspectie]
- "Oh ik zie hier een knop om te upgraden, ah ik heb iets gerepaired" [Was de repair knop]
- "Voor de rest geen idee wat ik hier kan doen" [build mode]
- "Daar is die bug die ik ook in de gif zag" [leeg vakje in de match 3]
- "Oh, daar is het totaal niet geregistreerd" [Match 3 maken/swappen]
- "Ik denk dat de matching systeem nog uitgewerkt kan worden"

### Conclusie

#### Positief
- De build menu ziet er cool uit

#### Negatief
- De rank system is onduidelijk, en lijkt op als een half ingekleurde icon
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/49)
    - [In Trello](https://trello.com/c/0rjvJUII/193-us-36-als-artist-wil-ik-een-custom-icoon-for-the-rank-emblem)
- Het is onduidelijk wat je kan doen in de build mode
- Settings menu doet niks
- De game brak compleet en ramses kon niet doorspelen

#### Bugs
- De match 3 system heeft nog super veel game breaking bugs

# Sprint 2

## User 2 - Jonas

Bekijk de footage op [YouTube](https://www.youtube.com/watch?v=ySlYLPVWzkc)

### Feedback

- "Settings knop die werkt niet"
- "Dat is een kleine grid"
- "Ooh dit is cool" [In build menu]
- "Ik heb geen geld? Ok? Geld krijgen. Get yo money up not yo funny up"
- "Ik heb geen geld?? Where's my money??"
- "Ik vind dit heel vet" [Wij hadden het over de UI]
- "Die rank opbouwen lijkt alsof ik in rainbow six siege zit"
- "WWOOWW!!" [Zat in de match 3 te spammen en alle icons vlogen weg]
- "Ik zie niet zo heel veel want die andere robot guy is bevroren in schok"
- "Ik kan nogsteeds mergen" [Nadat een match was afgelopen]

### Conclusie

#### Positief
- De build menu is cool

#### Negatief
- Rank icoon lijkt op iets uit Rainbow Six Siege
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/49)
    - [In Trello](https://trello.com/c/0rjvJUII/193-us-36-als-artist-wil-ik-een-custom-icoon-for-the-rank-emblem)
- Vijandelijke robot moet animaties krijgen
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/53)
    - [In Trello](https://trello.com/c/R9SHHcBa/194-us-37)

#### Bugs
- Geen geld als je een gevecht wint
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/39)
    - [In Trello](https://trello.com/c/vHpi0DAs/195-us-37-als-speler-wil-ik-geld-verdienen-als-ik-win)
- Mergen nadat een gevecht af is moet onmogelijk zijn
- Match 3 iconen beter laten tweenen zodat ze niet overal naartoe kunnen vliegen

## User 3 - Min

Bekijk de footage op [YouTube](https://www.youtube.com/watch?v=oibOnwAwGqQ)

### Feedback

- [Begon eerst stil te spelen van menu naar arena]
- "Waarom worden automatisch die 3 niet gematched?"
- "Omg ik kan die gele niet aanraken" [Match 3]
- "Als speler moet ik punten krijgen om aan te vallen op rood?" [Hadden het over de game loop]
- "Too poor, hoe krijg je geld??"
- "Ja is wel leuk, ik vind de art leuk"

### Conclusie

#### Positief
- De art is leuk (naderhand nog besproken, de arena scene, de garage is nog kaal)

#### Negatief
- Match 3 matched niet automatisch

#### Bugs
- Match 3 swapped soms niet zijn directe buren

# Sprint 3

## User 4 - Zico

Bekijk de footage op [YouTube](https://www.youtube.com/watch?v=mTIxX5WTBtE)

### Feedback
- "Ik ben wel erg positief over de menu, erg leuk"
- "De knoppen hadden van mij wel meer kleur mogen hebben"
- "De bar is echt sick, is echt f*cking mooi, wie de f*ck heeft die gemaakt"
- "Ik vind de animaties erg leuk"
- "Ik ben winner!"
- "De graphics die zijn erg positief, daar ben ik blij mee"
- "Ik vind de UI ook wel mooi"
- "De grid voelt klein, ik heb ook erg lange vingers, dus het is moeilijk om de rest van het grid te zien"
- "Er is veel visual clarity tussen de icons dus dat is top"
- "Het is een beetje laggy" [Kwam door Ferron zijn telefoon]
- "Oh my god het is GAMBLING!!!"
- "Wow ik heb een rare!" [In build menu]
- "Too poor! Omg, [Checkt huidige build], wat doet het? Ik heb de part maar waar moet ik ze selecten"
- "Waar zijn de items gestored? Ik heb ze net gekocht"
- "De bar is sowieso meer gevult dan de eerste keer"
- "Het gaat wel sneller naar mijn idee met mijn nieuwe spullen"
- "Ik merk wel dat als er al dingen vallen in een match 3 positie dan gebeurd er niks"
- "Voor de rest, honestly ik vind het visually heel erg cool"
- "Weetje, het is een game, en uh- dat kan ik niet zeggen"
- "Ik heb een positieve ervaring, komt mede door dat het smooth speelt"
- "Ik ben echt nogsteeds impressed met die bar, die vind ik echt cool"

### Conclusie

#### Positief
- De main menu ziet er goed uit
- De battle bar ziet er SUPER goed uit
- De animaties van o.a. het menu en de speler zijn leuk
- Er is duidelijke visual clarity tussen de iconen
- De game voelt smooth in gameplay (laggy door Ferron zijn telefoon)

#### Negatief
- De basic knoppen (main menu, terug knop in arena) had wel meer kleur mogen hebben
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/57)
    - [In Trello](https://trello.com/c/ueKm0qy7/196-us-38-als-speler-wil-ik-een-duidelijker-verschil-tussen-klikbare-knoppen-en-informatie-text)
- De grid voelt klein aan, mag groter
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/50)
    - [In Trello](https://trello.com/c/urIQBaZe/183-us-31-als-developer-wil-ik-de-laatste-usertesting-feedback-implementeren)
- Het is onduidelijk hoe parts rollen en replacen werkt, alsof er een inventory moet zijn
- Er is soms een match in het grid maar die wordt niet gezien als een match voordat de speler het swapped

#### Bugs
- Game is laggy op minder goede telefoons

## User 5 - Merlijn

Bekijk de footage op [YouTube](https://www.youtube.com/watch?v=9SWTN5HHm68)

### Feedback
- "Ik vind die POV verandering wel heel mooi"
- "Als er 3 op een rij staan activeren ze niet, dat valt mij op"
- "Het is best wel statisch" [Animaties]
- "Ik zie wel die- ik neem aan dat het een health bar is?"
- "Zo, het wilt gewoon niet" [Match werdt niet gemaakt]
- "Jammer dat ik niet iets van een bonus krijg, bijvoorbeeld als ik 5 op een rij krijg ofzo"
- "Oh- Niks werkt of zoiets? De hele game is gewoon..."
- "Ik zie dat de tijd de hele tijd terug ga? Is dat een feature?"
- "Ik snap ook niet een beetje wat het nut is van de timer"
- "Ik zie build, ik neem aan- oohhh sickkk"
- "Zo, ik snap even niet hoe ik het kan veranderen eigenlijk"
- "Oh omdat ik hierzo roll parts doe"
- "Je kan hem ook zelfs repareren, ik vind het wel echt cool"
- "Omdat het midden op het scherm zo gehighlight is had ik niet door dat er een roll knop was"

### Conclusie

#### Positief
- Het is cool dat je parts kan repareren
- De build mode is heel cool, nadat Merlijn er achter kwam dat het bestaat
- De steeds veranderende camera angles zijn cool en maken de game dynamischer

#### Negatief
- De game voelt nog wat statisch aan, ook door animaties
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/53)
    - In Trello [US 23](https://trello.com/c/gMMNtLs2/153-us-23-als-speler-wil-ik-levendige-en-dynamische-camera-movement-in-de-arena-om-het-spel-meer-levend-te-maken?search_id=05865483-547f-45fb-ab00-c04918334b39) en [US 37](https://trello.com/c/R9SHHcBa/194-us-37-als-speler-wil-ik-dat-de-vijandelijke-robot-visueel-terug-vecht?search_id=548dbad2-aec1-48ff-af9e-37e2ad8d26f3)
- Als je 3 op een rij heb en deze niet zelf activeerd, dan is er geen match
- Het nut van de battle bar is niet duidelijk
- Parts inzien en rollen voor parts heeft geen duidelijke onderscheiding

#### Bugs
- De match 3 en de complete game loop kan stoppen als je buiten de rand van het grid probeert te slepen

## User 6 - Erwin

Bekijk de footage op [YouTube](https://www.youtube.com/watch?v=_B87ggVF7BQ)

### Feedback
- "Die icoontjes vind ik ook niet heel verhelderend"
- "Naja ik heb geld dus ik ga wel iets drukken [knoppen]"
- "18 om hem te repareren, oh hij is stuk schijnbaar"
- "Dus dit is alleen om te repareren niet om te bouwen"
- "Ik vind het er trouwens ook vet uit zien het menu" [Zat in main mennu]
- "Ook dat kleine detail met die lijntjes in de tv is cool"
- "Ik vind de hoek leuk waar die poppetjes in staan"
- "Oh hij reageert heel raar, hij deed niet wat ik dacht"
- "ik volg het gevecht niet echt omdat ik naar het scherm naar mijn match zit te kijken"
- "Ah het is wel vet als je naar het scherm [gevecht] kijkt"
- "Vind ik ook raar dat hij al een match heeft en hem niet weghaalt"
- "En deze match werkt niet?" [correcte match 3 clearde niet na swipen]
- "Ik heb nu geen idee of ik het nou goed of slecht doe, ik zie wel een balkje heen en weer gaan maar die is bijna helemaal rood dus ik doe het niet goed denk"
- "Ik ga bijna dood denk, dus ik moet wat sneller matchen, wat naar is omdat het match systeem niet lekker werkt"
- "Ik heb niet het gevoel dat er chains [combo en auto-clear op een match] komen, vind ik wel jammer, ik mis wel echt een soort kettingreactie"
- "Oh je kan ze ook schuin matchen, maar dat deed ik niet"
- "Het voelt nu meer een beetje als gokken dan als daadwerkelijk matchen"
- "De gameplay verder met die game [gevecht] ziet er wel echt heel tof uit"
- "Ik moet wel zeggen dat het heel lang duurt, ik heb het gevoel dat ik allang had moeten winnen"
- "Ja dit is een coole, oké winner"
- "Nou ik heb het gevoel dat ik een hele hoop heb verdiend, wat niet zo is..."
- "Is er iets beschadigd geraakt?" [opende elke part om te checken]
- "Ik vind het wel jammer dat je geen feedback krijgt dat iets een knop is"
- "Verwacht ook dat hij een soort van reageert als je er op klikt"
- "Ja ik heb niet meer zo'n zin om nog een potje te doen, komt doordat dat matchen gewoon niet lekker werkt, dat is wel jammer"
- "Zou alleen wel wat effecten willen hebben nog in die animaties, met namen vonken ofzo ik mis iets, vooral met die robots vonken en vlammen ofzo"
- "Ik zou nog wat muziek in de game willen en sound effects, ik kan me voorstellen dat het cooler zou zijn met een muziekje dat iets episch enorm zou kunnen helpen met de sfeer"
- "Trouwens ie eh balk ziet er wel heel cool uit met die animatie"
- "Qua graphics is het echt wel een top game hoor, het ziet er supervet uit"
- "Ok heb ik nou iets gewonnen? --- Oh ja meer geld"
- "Ohhh deze knop, dat was een knop? Ja nou je het zegt hoe heb ik dat kunnen missen"
- "Maar die had ik toch al? Waarom zou ik geld uitgeven voor iets dat ik al heb?" [build mode]
- "Het voelt alsof het de moeite waard is om dit te kopen"
- "Ik zie verder ook niks veranderen in de robot [visueel]"
- "Ik zie ook niet echt hoeveel damage ik doe"
- "Hij is helemaal dood..." [Match 3 stopte ermee]
- "En ik vraag me af waarom daar een heel groot blok kaas ligt"
- "Ik zie absoluut de potentie van de game, maar ja het is echt om dit verkoopbaar te maken moet het matchen gewoon goed werken"
- "Ik denk ook dat het bouw systeem wel meerwaarde heeft"


### Conclusie

#### Positief
- Het menu ziet er cool uit
- De interlace is een cool klein effect
- De camera posities in de arena zijn cool
- Het gevecht is cool als je er naar kijkt
- De gameplay ziet er cool uit
- Transities en tweens tussen menus en scenes zien er mooi uit
- De battle bar animaties zien er cool uit
- Qua graphics is het een top game
- Hij ziet absoluut de potentie in de game, en als de gameplay meer inhoud krijgt zou het zelfs verkoopbaar kunnen zijn
- Het bouwsysteem heeft meerwaarde aan de gameplay

#### Negatief
- Knoppen moeten duidelijker inklikbaar zijn, en er moet een visueel verschil zijn tussen de knoppen en info panelen (zoals bij de geld/rollen knoppen)
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/57)
    - [In Trello](https://trello.com/c/ueKm0qy7/196-us-38-als-speler-wil-ik-een-duidelijker-verschil-tussen-klikbare-knoppen-en-informatie-text)
- De part icons zijn niet helder over wat het representeerd
- Je let niet op het gevecht omdat je bezig bent met de match 3
- Het zou cool zijn als er een combo/chain mechanic zou zijn, het zou de game meer diepgang geven
- Het is niet duidelijk wanneer en welke part beschadigd is
- Het is niet duidelijk wat de battle bar is
- Er mist nog visuele feedback o.a. particles en sound effects
- Het is niet duidelijk dat parts rollen willekeurig is, en zou duidelijk moeten aangeven dat je niet altijd een betere part krijgt
- Daarbij lijkt Erwin er vanuit te gaan dat je met geld je parts kan upgraden, en niet hoeft te rollen voor parts
- Je ziet niet hoeveel damage je doet, dit zou meer visuele clarity kunnen geven over de invloed van part upgrades
- Er veranderd visueel niks aan de robot na part upgrades
- Je verdient te weinig geld
    - Opgelost in [deze pull request](https://github.com/TimothyKuijper/bits-and-bots/pull/60)
    - [In Trello](https://trello.com/c/vO9XUy2e/202-us-39-als-speler-wil-ik-meer-geld-overhebben-voor-parts)

#### Bugs
- Match 3 matched soms niet
- Match 3 loopt vast (out of bounds error)