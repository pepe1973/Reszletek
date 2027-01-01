### **A kód magyarázata**

```csharp
string? sor = sr.ReadLine();

if (sor != null)
{
    string[] tomb = sor.Split(';');
    string nev = tomb[0];
    int ar = Int32.Parse(tomb[1]);
    string tem = tomb[2];
    double mag = Double.Parse(tomb[3]);
    bool vanE = Boolean.Parse(tomb[4]);
    int? od = string.IsNullOrWhiteSpace(tomb[5]) ? null : Int32.Parse(tomb[5]);
    int? ed = string.IsNullOrWhiteSpace(tomb[6]) ? null : Int32.Parse(tomb[6]);
    LegoFigure lf = new(nev, ar, tem, mag, vanE, od, ed);
    LegoLista.Add(lf);
}
```

- `sr.ReadLine()` – Beolvassa a fájl következő sorát.
- `if (sor != null)` – Ellenőrzi, hogy sikerült-e sort beolvasni.
- `sor.Split(';')` – A pontosvesszők mentén részekre bontja a sort, és egy tömbbe helyezi az adatokat.
- `tomb[0]`**,&#x20;**`tomb[1]`**&#x20;stb.** – A tömb elemeiből kiolvassa az egyes adatokat.
- `Int32.Parse()` – Egész számmá alakítja a szöveget.
- `Double.Parse()` – Tizedes törtszámmá alakítja a szöveget.
- `Boolean.Parse()` – Logikai (`true` vagy `false`) értékké alakítja a szöveget.
- `string.IsNullOrWhiteSpace()` – Ellenőrzi, hogy a szöveg `null`, üres vagy csak szóközöket tartalmaz-e.
- `? :` – A feltételes (ternary) operátor. Ha a feltétel igaz, az első, ha hamis, a kettőspont utáni értéket adja vissza.
- `new LegoFigure(...)` – Létrehoz egy új LEGO figura objektumot a beolvasott adatokból.
- `LegoLista.Add(lf)` – Hozzáadja az új objektumot a LEGO figurákat tároló listához.

### **Az IsNullOrWhiteSpace() függvény**

A `string.IsNullOrWhiteSpace()` egy statikus metódus, amely megvizsgálja, hogy a megadott szöveg:

- `null` értékű-e;
- üres-e (`""`);
- kizárólag szóközöket vagy más üres karaktereket tartalmaz-e (például tabulátort).

**Példa:**

```csharp
string.IsNullOrWhiteSpace(null);   // true
string.IsNullOrWhiteSpace("");     // true
string.IsNullOrWhiteSpace("   ");  // true
string.IsNullOrWhiteSpace("Lego"); // false
```

A kódban azért használjuk, mert az `od` és `ed` változók `null` értéket is kaphatnak. Ha a fájlban ezekhez az adatokhoz üres mező tartozik, akkor nem próbáljuk meg egész számmá alakítani.

```csharp
int? od = string.IsNullOrWhiteSpace(tomb[5])
    ? null
    : Int32.Parse(tomb[5]);
```

Vagyis: ha az adat üres, akkor `null` lesz az értéke, egyébként egész számmá alakítjuk.
