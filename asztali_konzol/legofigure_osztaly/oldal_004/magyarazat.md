### **A kód magyarázata**

```csharp
// Sima (null értéket nem kapó) Property-k
public string? Nev { get; set; }
public int Ar { get; set; }
public string? Tematika { get; set; }
public double Magassag { get; set; }
public bool VanE { get; set; }
```

A kód öt nyilvános tulajdonságot (Property-t) hoz létre, amelyek egy LEGO figura adatait tárolják.

- `Nev`: a figura neve. Szöveges adat, amely `null` értéket is kaphat.
- `Ar`: a figura ára, egész szám.
- `Tematika`: a figura témaköre. Szöveges adat, amely `null` értéket is kaphat.
- `Magassag`: a figura magassága, tört szám.
- `VanE`: logikai érték, amely a figura meglétét jelzi (`true` vagy `false`).

### **A mezők (Fields) és a tulajdonságok (Properties) közötti különbség**

C# nyelvben a mezők és a tulajdonságok egyaránt az objektumok adatainak tárolására és elérésére szolgálnak, de működésük eltérő.

**1. Mezők (Fields)**

A mezők az osztályon belül deklarált változók, amelyek közvetlenül tárolják az adatokat.

```csharp
private int osszesDarabszam;
private int eladottDarabszam;
```

- Közvetlenül tárolják az értékeket.
- Általában `private` módosítóval hozzuk létre őket.
- Az osztály saját metódusai használhatják és módosíthatják őket.

**2. Tulajdonságok (Properties)**

A tulajdonságok ellenőrzött hozzáférést biztosítanak az adatokhoz. A `get` segítségével lekérdezhetjük, a `set` segítségével módosíthatjuk az értéküket.

```csharp
public string? Nev { get; set; }
public int Ar { get; set; }
```

- A `get` az érték lekérdezésére szolgál.
- A `set` az érték beállítására szolgál.
- Lehetővé teszik az adatokhoz való szabályozott hozzáférést.
- Használatuk különösen előnyös, ha később ellenőrzéseket szeretnénk beépíteni.

### **Összehasonlítás**

| Mező (Field)                   | Tulajdonság (Property)           |
| ------------------------------ | -------------------------------- |
| Közvetlenül tárolja az adatot. | Hozzáférést biztosít az adathoz. |
| Általában `private`.           | Gyakran `public`.                |
| Nincs `get` és `set`.          | Lehet `get` és `set`.            |
| Egyszerű változó.              | Lehet ellenőrzési logikája.      |

**A lényeg:** A mező az adat tárolására, a Property pedig az adatok elérésére és szabályozott módosítására szolgál. Egy automatikus Property (`{ get; set; }`) esetén a C# fordító a háttérben egy rejtett mezőt is létrehoz az érték tárolására.
