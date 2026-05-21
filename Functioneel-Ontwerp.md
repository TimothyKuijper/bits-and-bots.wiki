_Klik [hier](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#scope-veranderingen) voor het verschil tussen het design doc en het resultaat._

## Content

1. [Introduction](#1-introduction)
    - [Scope](#11-scope)
    - [Elevator Pitch](#12-elevator-pitch)
2. [Game Overview](#2-game-overview)
    - [Concept](#21-concept)
    - [Audience](#22-audience)
    - [Genre](#23-genre)
    - [Setting](#24-setting)
    - [Game Structure](#25-game-structure)
    - [Player](#26-player)
    - [Game Flow](#27-game-flow)
    - [Look & Feel](#28-look--feel)
        - [Look](#look)
        - [Feel](#feel)
3. [Gameplay Overview](#3-gameplay-overview)
    - [Objectives](#31-objectives)
    - [Progression](#32-progression)
        - [Parts](#parts)
        - [Opponents](#opponents)
    - [Difficulty](#33-difficulty)
4. [Mechanics](#4-mechanics)
    - [Money](#41-money)
    - [Buildmode](#42-buildmode)
        - [Match 3](#match-3)
        - [Parts](#parts-1)
            - [Weapon](#weapon-arms)
            - [Body](#body)
            - [CPU](#cpu)
            - [Movement Module](#movement-module-think-of-legs-or-tank-threads)
            - [Head](#head)
        - [Part Breaking](#part-breaking)
    - [Rank](#43-rank)
    - [Combatmode](#44-combatmode)
        - [Battle Bar](#battle-bar)
        - [Action Blocks](#action-blocks)
        - [Special Blocks](#special-blocks)
        - [Opponents](#opponents-1)
        - [Perfect Clear](#perfect-clear)
    - [Customization](#45-customization)
5. [Graphics](#5-graphics)
6. [Audio](#6-audio)
    - [Garage](#61-garage)
    - [Battle](#62-battle)
7. [Narrative](#7-narative)
8. [Characters](#8-characters)
9. [Game World](#9-game-world)

## 1 Introduction

### 1.1 Scope

This document is meant for both the developers/artists and the client to get clear scope and oversight of the games direction.

### 1.2 Elevator Pitch

"Bits & Bots" is a Match-3-Meets-Robotwars game; you match 3 to counterattack your opposing warriors and upgrade your robot afterwards. Defeat all the robot warriors in the league to become the robo-champion!

## 2 Game Overview

### 2.1 Concept

The objective of the game is to progress as high as you can with increasing difficulty in match 3. Each time you defeat an opponent you gain money and status. In buildmode you upgrade and repair your robot for the next battle. The final goal here rank as high as possible by defeating opponents.

### 2.2 Audience

The audience of the game are middle-age/young adults who like to relax and grind after work or play for fun. It's a match 3 game so it requires strategic thinking.

### 2.3 Genre

Bits & Bots is mainly a match 3 game, with some management sim elements. The game is also inspired by things like robotwars.

### 2.4 Setting

The world is unhabital so the people were forced to live above the clouds. It has soft dystopian setting. With people struggling to stay a foot in the cloud city's build by robots, there's a lot of organized criminality. With the organized criminal groups and a lot people interested in robot's, the illegal robot fight industry got really big. So big that it's the biggest event in the cloud city's to date.

### 2.5 Game Structure

The game scales up infinitely by ranking up and scaling opponents based on the players rank and slightly on their used parts. You can see this as gaining status and fame in the world of battling robots.

### 2.6 Player

MC's dream is to become the best robot mechanic. He wants to prove this by participating in a robot fighting tournament; by creating and upgrading new robots every time, he improves his skills and climbs the leaderboard to become number 1. He does this by defeating increasingly stronger opponents.

### 2.7 Game Flow

In build mode, you fish for new parts by playing the match 3 and use money to repair or upgrade your parts.

After this you go to the level select. Here you pick your next opponent each influencing your rank in a different way.

In battle mode, you play match 3.

### 2.8 Look & Feel

Game should feel snappy in everything gameplay related. As soon as you have your input down, the game reacts. UI instead should still feel quick, but activate on input up to give the player some control of their decisions. Pacing between screens should feel snappy and quick (fast loading times). Everything should also feel mechanical with their smoothing and feel.

## 3 Gameplay Overview

### 3.1 Objectives

Your objective is to be the robot champion. Your secondary objective to be able to achieve your first objective is upgrading your robot. In combatmode, your objective is to beat your opponent by filling the bar with your color.

### 3.2 Progression

#### Parts

Parts are the main way to buff up the player in their progression. These parts are acquired in build mode after a playing match 3 and using resources to purchase them. After fighting enemies and not maintaining your parts well enough they can start to break and become less effective.

#### Opponents

The game has an infinite scaling system on enemies using a status bar that shows your rank. Everytime you win you level up, and everytime you lose you level down. The higher level you are the stronger opponents you face.

### 3.3 Difficulty

Difficulty affects the opponents their attack speed and how quickly they can drain you. Overall this may also affect the parts you can find during buildmode. Overall game difficulty scales up infinitely the higher your rank is.

## 4 Mechanics

### 4.1 Money

Money is the main way to get new parts and repair them. This is earned from combat but also finding new parts.

### 4.2 Buildmode

Buildmode is the main progression of the player to get stronger. Buildmode allows you new parts or repair your previous ones.

#### Match 3

Match 3 is the way to find new parts. These new parts (when you find them) can then be purchased with your money. Each type of block in the grid during match 3 in buildmode decides what type of part you will find. Found parts their value and rarity are scaled on your rank (see [4.3 Rank](#43-rank)).

#### Parts

Parts dictate the players their power in combat. Each part does damage but is recontextualized. There are a couple types of parts, each with their own role:

- Head
    - Intimidation animation (think like scaryface animation in Pokemon)
- Weapon (arms)
    - Punch
- Body
    - Body bump
- CPU
    - Hacking
- Movement module (think of legs or tank threads)
    - Kick

Each part type has a default version that the player comes equipped with at the start of the game.

#### Part Breaking

After a battle, each part takes -1 health. It is important to note every part has their own amount of health to make lower tier parts still viable in the long game. When a part reaches 0 it breaks, and it becomes weaker using a modifier.

### 4.3 Rank

This game has an infinite scaling system that scales opponents based on your rank bar that levels up when you win a match and goes down when you lose. To keep matches fair, enemies are somewhat scaled based on your gear, to avoid getting the best parts and having no appropriate challenge, think of rank + gear level * rank scale. This needs a fair amount of balancing.

Opponents are the same for everyone since randomizing them is based on a constant seed to avoid the game being totally random so it is still feeling balanced. Scaling these enemies works like having several default profiles using the tick system (see [4.4 Opponents](#opponents-1)) but scaling these up with sometimes shorter tick times.

### 4.4 Combatmode

In combatmode you fight your opponent. There are several mechanics that are important here to know how to win. In Combatmode the player fights by playing on the match 3 grid.

#### Battle Bar

The battle bar is the main mechanic of battle mode. This encompasses the overall lose and win condition. When fully taken by your opponent you lose, but when it is filled by your color; you win.

#### Action Blocks

These types of blocks are the players source of damage. When matched on the match 3 grid you play their type of attack using the noted part. Please see [4.4 Battle Bar](#battle-bar) and [4.2 Parts](#parts-1) for more information on how the bar exactly works and what parts exactly do. These blocks can always be moved and matched with others of the same type. The more blocks match the more the damage is scaled.

- Attack Blocks
    - Uses weapon part
- Guard Blocks
    - Uses body part
- Chip Blocks
    - Uses CPU part
- Movement Blocks
    - Uses movement module part
- Skill Blocks
    - Uses head part

#### Special Blocks

Blocks that do special effects when adjacent to matched blocks. These cannot be moved by themselves. Each of these types has their own spawnrate value.

- Scrap
    - Gives the player money. See [4.1 Money](#41-money)
    - 75% chance spawnrate
- Bombs
    - Destroy blocks (any type of block) in a 3*3 radius
    - These can also activate other bombs
    - 30% chance spawnrate
- Panzer
    - These blocks are mostly just a way to limit a player their options
    - 50% chance spawnrate. Can only spawns when a bomb spawns near
- Reroll
    - Rerolls blocks in their row. Always goes horizontal
    - 30% chance spawnrate
- Chaos
    - Spawns with a specific color. When matched with a matching pair (match 3) it removes every block of the same color in the grid
    - 10% chance spawnrate

#### Opponents

Opponents are the enemies you will challenge in this game. Even though the opponents are all acting like timers in a way, they do have patterns to understand. The way this works is the tick system. Every tick has a set amount of time till the next tick and after reaching the final tick, repeats the cycle. Example (each number is X seconds wait time):

A slow and easy enemy would do:

- 5 > 5 > 8 > Repeat

A faster and more challenging opponent would do:

- 2 > 5 > 1 > 1 > 0.25 > Repeat

Some enemies will also have randomized tick times, to make them feel a bit more chaotic and throw players off their rhythm. This should be limited in production however to keep the game still predictable enough and not super RNG reliant.

Each tick also has a set amount of damage it projects onto the destruction bar, see [4.4 Battle Bar](#battle-bar) for more information. The tick system allows the player to sort of strategize some blocks more then others in combat and also removes the player to always stress and get completely overwhelmed.

#### Perfect Clear

Getting a full grid clear does damage calculated using every part together.

### 4.5 Customization

In the garage, you can click on a part and using the left/right arrows on their respective side of the screen to switch to the previous/next skin in any given list of skins for that part. If a skin is not yet unlocked a button will show up to buy it with a set amount of money (see [4.1 Money](#41-money)).

## 5 Graphics

Graphically the game has some grunge and a dark futuristic tone, but somewhat in a cartoony fashion kinda like Team Fortress 2. To cut through the darkness and reflect the player their journey, streetart and some cuteness like stickers for the match 3 is used.

## 6 Audio

Every sound that is visually something machine like needs to sound mechanical and heavy. Every single interaction should also have a soundbite tied to its motion.

### 6.1 Garage

The audio in the garage scene is calm and serene; perfect for chilling out after a tough battle. Buttons sound clicky, like pressing keys on a keyboard, and the music in the background sounds like a radio.

Getting a new part needs to sound exciting, like a small jingle.

### 6.2 Battle

Before the match starts, an announcer sets the stage and the crowd starts cheering. 

Everything the player does sounds heavy and has some oomph and energy to it. Bassy hits are important whenever the player strikes the enemy. The crowd is cheering in the background depending on how well the player is doing.

## 7 Narrative

The game takes place in a tournament held every 4 years; open to anyone that can pilot robots. You will rise the ranks to eventually become a champion! The champion is allowed to make one wish that when possible, is granted. You can imagine lots of people (even from the surface) come here to celebrate and watch this tournament, however the bold come to participate. Open to anyone means even people from the surface come here to prove themselves and make their dreams come true. This tournament is shown live from all over the globe after all, so make it count.

You are an individual who came from the surface but shown commendable strength piloting robots. One day you were approached by a retired pilot who saw potential in you, which resulted in you coming to the the sky and making the slums your home to prepare for the tournament to make YOUR dreams come true.

## 8 Characters

This game has no actual solid characters. The player is an unknown human entity that controls their robot, fighting other robots in the arena.

## 9 Game World

The game takes place in the future where because of countless wars, man has torn the earths surface. This means the surface has become uninhabitable and many fled to the sky, building new cities and civilizations.

These skylands are giant domes made of metal. Because of how the sky became different due to pollution and such in the past, these domes walls show blue and starry night skies using giant LCD panels all around. Each dome in a "country" (a group of sky domes) has a different purpose, like say a pleasure district dome, commercial district dome, et cetera. There are even nature domes to either cultivate farmland or to preserve nature!

There are still some who live on the surface however. These people were either never able to join a dome when humanity decided to live in the sky due to either financial situations or being discriminated, dogs of war that just couldn't join or people who were sentenced to stay or live on the surface. The surface now is a giant wasteland of trash from the domes and rubble of the past wars. The skies are polluted and dangers are plenty (from mutated predators to raiders!). Though dangerous, there are still many who make ends meet, and started cities of their own to once again walk the surface.

# Scope Veranderingen

Aangezien tijdens development een aantal ideeën door de mand zijn gevallen kun je hier een lijst vinden van wat aangepast of weg gesneden is uit het [functioneel ontwerp](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#content).

* [Match 3 Damage Combinaties](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#match-3-damage-combinaties)
    * [Perfect Clear](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#perfect-clear-1)
* [Speciale Match 3 Blocks](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#speciale-match-3-blocks)
* [Match 3 in Garage](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#match-3-damage-combinaties)
* [Robot Aanpassen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#robot-aanpassen)
* [Merge Specifieke Animaties](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#merge-specifieke-animaties)
* [Audio](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp/_edit#audio)

## [Match 3 Damage Combinaties](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#action-blocks)

In de design hebben we het over verschillende normale blokken die wanneer gematcht schade doen met hun specifieke onderdeel. Dit is helaas gescrapped doordat het match 3 systeem hier geen ruimte voor gaf.  

### [Perfect Clear](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#perfect-clear)

Dit heeft ook de perfect clear mechanic irrelevant gemaakt waardoor nu elke match schade doet met alle onderdelen bij elkaar.  

## [Speciale Match 3 Blocks](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#special-blocks)

Er waren verschillende blokken die speciale functies hadden in het match 3 grid, maar helaas door moeite met het match 3 systeem is dit niet van toepassing gekomen door hoe simpel en statisch het huidige systeem is. 

## [Match 3 in Garage](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#match-3)

Doordat het match 3 systeem niet op schema was lukte het niet meer om in de 2de sprint de match 3 te plaatsen in de garage scène. In plaats hiervan is er gekozen voor een [knop](https://github.com/TimothyKuijper/bits-and-bots/wiki/Technisch-Ontwerp#onderdelen-scherm) die willekeurig een onderdeel pakt uit een lijst van alle onderdelen in de game, maar om deze in te drukken moet je genoeg geld hebben om een kans te kopen.  

## [Robot Aanpassen](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#45-customization)

We hadden een customization system in gedachten om het model van de speler hun robot aan te kunnen passen. Dit was helaas veel te groot in scope voor de tijd die we hadden dus is niet in de game gekomen.

## [Merge Specifieke Animaties](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp#parts-1)

In het design stonden animaties die vast zaten op welke algemene blokken gematcht werden. Helaas viel dit uit scope doordat dit in de game overbrengen te moeilijk was binnen toen en de deadline.  

## [Audio](https://github.com/TimothyKuijper/bits-and-bots/wiki/Functioneel-Ontwerp/#6-audio)

Doordat audio geen prioriteit had tijdens development is dit niet van toepassing gekomen. Dit komt omdat wij de aandacht hebben besteed op de polish van andere features en documentatie hiervan.