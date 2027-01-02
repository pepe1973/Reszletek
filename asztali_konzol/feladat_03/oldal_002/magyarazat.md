### **A kód magyarázata**

```csharp
public LegoFigure(...)
{
    // A konstruktor többi utasítása
    if (this.Ar <= Legolcsobb) Legolcsobb = this.Ar;
    if (this.Ar >= Legdragabb) Legdragabb = this.Ar;
}
```

A konstruktor minden új LEGO-figura létrehozásakor ellenőrzi annak árát, és szükség esetén frissíti a legolcsóbb és a legdrágább figura árát.

- `this.Ar`: az aktuálisan létrehozott figura ára.
- `if (this.Ar <= Legolcsobb)`: ha az aktuális ár kisebb vagy egyenlő a korábban tárolt legolcsóbb árnál, frissíti annak értékét.
- `if (this.Ar >= Legdragabb)`: ha az aktuális ár nagyobb vagy egyenlő a korábban tárolt legdrágább árnál, frissíti annak értékét.

**A cél:** a figurák létrehozása során folyamatosan meghatározni a legalacsonyabb és a legmagasabb árat.
