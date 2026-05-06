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
