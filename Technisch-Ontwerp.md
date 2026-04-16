# Features
## Tick Systeem
Het tick systeem is gemaakt om vijanden aanvalpatronen te geven. Je kan hiermee een lijst van damage/delay in een ScriptableObject zetten om makkelijk patronen te maken en te geven aan de vijanden.

<img width="720" height="728" alt="image" src="https://github.com/user-attachments/assets/28caf041-ad95-412b-ad7e-b172eae51d33" />

Vervolgens kan je makkelijk in code deze runnen door een oneindige loop:
```cs
private IEnumerator RunTickPattern()
{
    foreach (var tick in tickPattern.Ticks)
    {
        OnAttack.Invoke(tick.Damage * damageMultiplier);
        yield return new WaitForSeconds(tick.Duration * speedMultiplier);
    }

    _runTickCoroutine = StartCoroutine(RunTickPattern());
}
```
<img width="366" height="436" alt="ezgif-52b6822f6d36d648" src="https://github.com/user-attachments/assets/1154af3a-c622-4822-befe-306bf88d111e" />

## Battle bar
### Code
De battle bar is eigenlijk alleen één float van 0-100, er is een EntityType enum die aangeeft of de damage van die float af moet gaan of erbij moet komen (ik heb voor een enum gekozen om verwarrende bools of ints te vermijden).
<img width="800" height="572" alt="ezgif-50c9611d799d80bc" src="https://github.com/user-attachments/assets/ffd7b3ac-04a1-4ef0-b888-9909a9394fb8" />

In de code kan je namelijk ook zien dat damage alleen een float en een slider aanpast (wat in het eindproduct een shader/GetFloat wordt)
```cs
public void Add(EntityType type, float amount)
{
    OnBarChanged.Invoke(type, amount);
    
    _barFillAmount += type == EntityType.Player ? amount : -amount;
    
    _sliderTween?.Stop();
    _sliderTween = battleSlider.ValueTo(_barFillAmount / 100, 0.4f, EaseType.OutCubic);

    if (_barFillAmount is > 0 and < 100) return;
    OnBarFull.Invoke(_barFillAmount >= 100 ? EntityType.Player : EntityType.Enemy);
    _barFillAmount = Mathf.Clamp(_barFillAmount, 0, 100);
}
```

### Art
De battle bar ziet er in de game uit als een mix van 2 bubbelende vloeistoffen:
<img width="800" height="207" alt="ezgif-54c349a01cc6f5d9" src="https://github.com/user-attachments/assets/9c36b1a5-1f9e-496a-82ef-c2d4286271e1" />

Dit was de uiteindelijke keuze na een paar concepten:
<img width="2058" height="700" alt="image" src="https://github.com/user-attachments/assets/c60d65e0-cfd1-42d7-b3ba-6f762a59531a" />


# Concepts
## Character
<img width="647" height="688" alt="Schermafbeelding 2026-04-08 140030" src="https://github.com/user-attachments/assets/2cd1d49c-00da-4738-a32c-8b928e2570bf" />

<img width="1476" height="181" alt="Schermafbeelding 2026-04-08 140142" src="https://github.com/user-attachments/assets/99c0323d-2389-4761-b6be-91cfb2b64687" />

<img width="1464" height="764" alt="image (1)" src="https://github.com/user-attachments/assets/0c2bae78-ca7b-4a65-af0b-103767531e52" />

## Tiles
<img width="656" height="470" alt="Schermafbeelding 2026-04-08 141214" src="https://github.com/user-attachments/assets/459843cf-4123-42b2-8a93-ad65f3576f0f" />

## Power ups
<img width="702" height="569" alt="Schermafbeelding 2026-04-08 141315" src="https://github.com/user-attachments/assets/ac0e4f8a-f53f-4421-b68c-dd304eb5cc0b" />

## Levels 
<img width="330" height="735" alt="Schermafbeelding 2026-04-08 134353" src="https://github.com/user-attachments/assets/d2b5817f-eb7e-4859-a7b1-a243a96f48c6" />

<img width="961" height="372" alt="Schermafbeelding 2026-04-08 135315" src="https://github.com/user-attachments/assets/17757c0c-f3a3-413d-8606-0aef30131c64" />

## Healthbar 
<img width="936" height="586" alt="Schermafbeelding 2026-04-08 140923" src="https://github.com/user-attachments/assets/aaff958e-a559-41ec-94fc-8642593c13f2" />

https://github.com/user-attachments/assets/4f4ea3e0-2017-4893-bf43-eee03215c135

