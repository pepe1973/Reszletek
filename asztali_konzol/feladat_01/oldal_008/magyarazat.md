### **A kód**

```csharp
public LegoFigure(...)
{
    // A konstruktor többi utasítása
    LegoSzam++;
}

// 1. Feladat
public static int LegoSzam = 0;


public static void LegofiguraSzamol()
{
    Console.WriteLine($"1.Feladat: A figurák száma: {LegoSzam}");
}
```

### **A kód magyarázata**

- `public static int LegoSzam = 0;` – Nyilvános, osztályszintű egész szám típusú változó, amely kezdetben 0 értéket kap.
- `LegoSzam++;` – A konstruktor minden meghívásakor eggyel növeli a változó értékét. Így minden új LEGO figura objektum létrehozásakor növekszik a számláló.
- `LegofiguraSzamol()` – Kiírja a létrehozott LEGO figura objektumok számát.
- `LegoSzam` – Az aktuális számláló értékét tartalmazza.

**Fontos:** A `LegoSzam++` utasítást a `LegoFigure` osztály konstruktorába kell elhelyezni. Így minden új objektum létrehozásakor automatikusan növekszik a számláló értéke.
