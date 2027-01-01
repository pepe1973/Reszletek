### **A kód magyarázata**

```csharp
public LegoFigure(string nev, int ar, string tem, double mag, bool vanE, int? od, int? ed)
{

}
```

A kód a `LegoFigure` osztály konstruktorát hozza létre. A konstruktor hét paramétert fogad, amelyek egy LEGO figura adatait képviselik.

- `public`: a konstruktor más osztályokból is elérhető.
- `LegoFigure`: a konstruktor neve, amely megegyezik az osztály nevével.
- `string nev`: a figura neve.
- `int ar`: a figura ára.
- `string tem`: a figura témaköre.
- `double mag`: a figura magassága.
- `bool vanE`: a figura meglétét jelző logikai érték.
- `int? od`: az összes darabszám (nullable egész szám).
- `int? ed`: az eladott darabszám (nullable egész szám).

### **A konstruktorfüggvény (Constructor)**

A konstruktor az osztály speciális tagfüggvénye, amely automatikusan lefut egy új objektum létrehozásakor.

**Fő feladatai:**

- Az objektum kezdeti állapotának beállítása.
- A szükséges adatok átvétele paramétereken keresztül.
- Az objektum mezőinek és tulajdonságainak inicializálása.

**Példa a használatára:**

```csharp
LegoFigure figura = new LegoFigure(
    "Harry Potter",
    5000,
    "Harry Potter",
    8.5,
    true,
    100,
    60
);
```

Az objektum létrehozásakor a konstruktor megkapja a megadott adatokat.

**Fontos:** A konstruktor neve mindig megegyezik az osztály nevével, nincs visszatérési típusa (még `void` sem), és egy osztálynak több, különböző paraméterezésű konstruktora is lehet. Ezeket konstruktor-túlterhelésnek (constructor overloading) nevezzük.

![konstruktorfuggveny.png](../kepek/konstruktorfuggveny.png)
