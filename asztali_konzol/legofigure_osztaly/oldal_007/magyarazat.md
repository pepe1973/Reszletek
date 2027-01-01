### **A kód magyarázata**

```csharp
public LegoFigure(string nev, int ar, string tem, double mag, bool vanE, int? od, int? ed)
{
    this.Nev = nev;
    this.Ar = ar;
    this.Tematika = tem;
    this.Magassag = mag;
    this.VanE = vanE;
    this.OsszesDarabszam = od;
    this.EladottDarabszam = ed;
}
```

A konstruktor feladata, hogy az újonnan létrehozott LEGO figura tulajdonságainak kezdőértékeket adjon a kapott paraméterek alapján.

- `this.Nev = nev`: beállítja a figura nevét.
- `this.Ar = ar`: beállítja a figura árát.
- `this.Tematika = tem`: beállítja a figura témakörét.
- `this.Magassag = mag`: beállítja a figura magasságát.
- `this.VanE = vanE`: beállítja, hogy a figura rendelkezésre áll-e.
- `this.OsszesDarabszam = od`: beállítja az összes darabszámot.
- `this.EladottDarabszam = ed`: beállítja az eladott darabszámot.

**A&#x20;**`this`**&#x20;kulcsszó:**

A `this` az aktuális objektumra hivatkozik. Segítségével az objektum saját tulajdonságait érhetjük el.

Például:

```csharp
this.Nev = nev;
```

A bal oldali `this.Nev` az objektum tulajdonsága, a jobb oldali `nev` pedig a konstruktor paramétere.

**A lényeg:** A konstruktor a paramétereken keresztül megkapja az adatokat, majd a `this` segítségével beállítja az új objektum tulajdonságainak értékeit.

![konstruktor_this.png](../kepek/konstruktor_this.png)
