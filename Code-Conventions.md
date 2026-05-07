## Hoe kies je een naam?

### Classes

| Code                     | Conventie                                                                |
| ------------------------ | ------------------------------------------------------------------------ |
| `public class Enemy`     | Class namen zijn altijd in het Engels en beginnen met een hoofdletter    |
| `public class EnemyShip` | Als een class bestaat uit meerdere woorden, gebruik **PascalCase**       |
| `public class EnemyShip` | Een class is altijd een **object** (zoals Weapon, Table, TargetFollower) |

---

### Variabelen

| Code | Conventie |
| --- | --- |
| `private int _speed`                           | private variabelen gebruiken **_camelCase** |
| `private int _scrollSpeed`                     | Ook als een private variabel uit meerdere woorden bestaat, gebruik ook **_camelCase**            |
| `[SerializeField] private int scrollSpeed`     | private serialized variabelen gebruiken **camelCase**   |
| `public const string HowToPlay = "howToPlay";` | const variabelen gebruiken altijd **PascalCase**, zelfs als ze private zijn       |
| `public int Speed { get; } = 5;`               | properties (variabelen met getters/setters) gebruiken ook **PascalCase**  |

---

### Functies / Methods

| Code             | Conventie                                                                 |
| ---------------- | -------------------------------------------------------------------------- |
| `Run();`         | Method namen zijn altijd in het Engels en gebruiken **PascalCase** |
| `QuickDraw();`   | Method namen zijn **werkwoorden**: Shoot, Drive, Walk, Run, FollowTarget, etc.    |

---

### Enums

| Code                     | Conventie                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| `public enum BlendTypes` | Enum namen zijn altijd Engels en gebruiken **PascalCase**                                |
| `ForceIds`               | Enum namen geven duidelijk aan dat ze een **collectie** van types zijn (EnemyTypes, WeaponIds, etc.) |

---

### Base Classes

| Code                  | Convention                                                                      |
| --------------------- | ------------------------------------------------------------------------------- |
| `public class Menu` | Een base class heeft altijd een generieke naam (weapon, bullet, state, menu, etc.) |

---

### `var`

Gebruik `var` als de type duidelijk is

```csharp
var name = "𝓙𝓸𝓬𝓱𝓮𝓶";
var strength = 255;
```

---

### Één variabel per lijn

**Goed voorbeeld:**

```csharp
var level = 5;
var size = 3;
```

---

### Gebruik referenties

Gebruik lokale variabelen als referenties om complexe object namen en onleesbare code te vermijden

**Slecht voorbeeld:**

```csharp
int l = gameTower[i].bullet.Count;
for (int i = 0; i < l; i++)
{
    if (gameTower[i].bullet[j].position.x > stageWidth ||
        gameTower[i].bullet[j].position.y > stageHeight)
    {
        Destroy(gameTower[i].bullet[j].gameObject);
    }
}
```

**Goed voorbeeld:**

```csharp
Bullet currentBullet;
int l = gameTower[i].bullet.Count;

for (int i = 0; i < l; i++)
{
    currentBullet = gameTower[i].bullet[j];
    if (currentBullet.position.x > stageWidth ||
        currentBullet.position.y > stageHeight)
    {
        Destroy(currentBullet.gameObject);
    }
}
```

---

### Ternary Operator

Gebruik de ternary operator om if/else in één lijn te schrijven

**Slecht voorbeeld:**

```csharp
Color targetColor;
if (isSelected)
{
    targetColor = Color.red;
}
else
{
    targetColor = Color.white;
}
```

**Goed voorbeeld:**

```csharp
var targetColor = isSelected ? Color.red : Color.white;
```

---

## Statement Structuur

### If / Else Statements

Gebruik altijd `{}` braces, behalve als je een guard clause maakt

```csharp
if (condition)
{
    statements;
}
else if (condition)
{
    statements;
}
else
{
    statements;
}
```

Probeer altijd if statements om te draaien om guard clauses te maken

Slecht voorbeeld:
```csharp
public void DoStuff()
{
    if(condition)
    {
        DoMoreStuff();
    }
}
```

Goed voorbeeld:
```csharp
{
    if(!condition) return;

    DoMoreStuff();
}
```

Haal altijd else statements weg als ze niet nodig zijn

```csharp
if(a)
{
    DoA();
}
else
{
    DoB();
}
```

In plaats daarvan, doe dit

```csharp
if(a)
{
    DoA();
    return; // return so it still functions like an if-else
}

DoB();
```

Dit is alleen mogelijk als er geen andere logica is, in dit voorbeeld zou het bijvoorbeeld niet kunnen:

```csharp
if(a)
{
    DoA();
}
else
{
    DoB();
}

DoC();
```

---

### For Statements

```csharp
for (initialization; condition; update)
{
    statements;
}
```

Hou de lengte van de lijst in een lokale variabel

```csharp
int l = bullets.Count;
for (int i = 0; i < l; i++)
{
    statements;
}
```

---

### Breaks

Gebruik altijd 'break;' als je het hebt gevonden

```csharp
int l = names.Count;
for (int i = 0; i < l; i++)
{
    if (names[i] == searchValue)
    {
        break;
    }
}
```

---

# Algemene Informatie

### Gebruik Prefixes

Gebruik beschrijvende prefixes. Bijvoorbeeld `currentSpeed`, `targetEnemy`, of `newBullet`.

```csharp
Enemy newEnemy = Instantiate(enemyPrefab);
```

---

### Don’t Repeat Yourself

Vermijd dubbele code

**Slecht voorbeeld:**

```csharp
if (randomNumber == 0)
{
    tower0.Aim(mouseX, mouseY);
    tower0.Shoot();
}
else if (randomNumber == 1)
{
    tower1.Aim(mouseX, mouseY);
    tower1.Shoot();
}
```

**Goed voorbeeld:**

```csharp
Tower shootingTower = towers[randomNumber];
shootingTower.Aim(mouseX, mouseY);
shootingTower.Shoot();
```

---

### Alles is standaard private

* Variabelen zijn **altijd private**
* Methods zijn private behalve als het echt nodig is

---

### Best Practice: Configureerbaarheid

Maak waardes configureerbaar in de Unity Editor, bijvoorbeeld:

* Speeds
* Strengths
* Strings
* Tags
* UnityEvents

Dit maakt code herbruikbaar en flexibel

---

### Open/Closed Principle

Code moet:

* **Open zijn voor uitbereiding**
* **Closed for modification**

Use inheritance, interfaces, and dictionaries.

**Bad example (hardcoded behavior):**

```csharp
if (newItem == "weapon")
{
}
else if (newItem == "map")
{
}
```

This must be changed every time a new type is added.

This should not ALWAYS be used, if you know for sure the code will not change throughout the project, it is ok to skip the overhead of keeping track of collections and hard-coding solutions if there aren't too many statements.