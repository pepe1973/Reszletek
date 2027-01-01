### **A kód magyarázata**

```csharp
public int? OsszesDarabszam
{
    get { return osszesDarabszam; }
    set
    {
        if (value == null) osszesDarabszam = 0;
        else osszesDarabszam = (int)value;
    }
}
```

A kód egy `OsszesDarabszam` nevű nyilvános Property-t hoz létre, amely az összes LEGO figura darabszámát kezeli.

- `public`: a Property más osztályokból is elérhető.
- `int?`: egész számot vagy `null` értéket fogadhat.
- `get`: visszaadja a `osszesDarabszam` mező aktuális értékét.
- `set`: beállítja a mező értékét.
- `value`: a Property-nek átadott új értéket jelenti.
- `if (value == null)`: ellenőrzi, hogy az átadott érték `null`-e.
- Ha az érték `null`, akkor a mező értéke 0 lesz.
- Ha az érték nem `null`, akkor a mező megkapja az átadott egész számot.

### **Hogyan működik?**

1. Ha a Property értéke `null`, akkor a mező értéke 0 lesz.
2. Ha a Property egy egész számot kap, akkor azt eltárolja a mezőben.
3. A `get` segítségével bármikor lekérdezhető a mező értéke.

**Példa:**

```csharp
LegoFigure figura = new LegoFigure();

figura.OsszesDarabszam = null;
Console.WriteLine(figura.OsszesDarabszam); // 0

figura.OsszesDarabszam = 150;
Console.WriteLine(figura.OsszesDarabszam); // 150
```

**Fontos:** A Property nullable (`int?`), de a háttérben használt `osszesDarabszam` mező nem nullable `int` típusú. A Property tehát a `null` értéket automatikusan 0-ra alakítja.

### **A get és set működése**

A `get` és `set` a Property hozzáférési blokkjai (accessors).

**get – érték lekérdezése**

A `get` akkor fut le, amikor lekérdezzük a Property értékét.

```csharp
int darabszam = figura.OsszesDarabszam;
```

A `get` visszaadja a mező aktuális értékét a `return` segítségével.

**set – érték beállítása**

A `set` akkor fut le, amikor új értéket rendelünk a Property-hez.

```csharp
figura.OsszesDarabszam = 150;
```

A `set` blokkon belül a `value` változó tartalmazza az átadott értéket. Ebben az esetben a `value` értéke 150.

**Összefoglalva:**

- `get`: kiolvassa és visszaadja az értéket.
- `set`: fogadja és beállítja az új értéket.
- `value`: a `set` által kapott új értéket jelenti.

### **A nullable adattípusok**

A nullable (nullázható) adattípusok lehetővé teszik, hogy egy változó vagy tulajdonság ne csak konkrét értéket, hanem `null` értéket is tárolhasson.

C# esetén a `?` jelölés mutatja, hogy az adott típus megengedheti a `null` értéket.

**Példák:**

```csharp
public string? Nev { get; set; }
public int? Ar { get; set; }
```

- `string?`: a szöveges tulajdonság értéke lehet szöveg vagy `null`.
- `int?`: az egész szám típusú tulajdonság értéke lehet egész szám vagy `null`.

**Mi a különbség a nullable és a nem nullable típusok között?**

| Típus     | Kaphat null értéket? |
| --------- | -------------------- |
| `string?` | Igen                 |
| `string`  | Alapesetben nem      |
| `int?`    | Igen                 |
| `int`     | Nem                  |
| `double?` | Igen                 |
| `double`  | Nem                  |
| `bool?`   | Igen                 |
| `bool`    | Nem                  |

**Fontos:** A `string?` nullable referencia típus, míg az `int?`, `double?` és `bool?` nullázható értéktípusok. A nullable referencia típusok ellenőrzése fordítási időben történik, míg a nullázható értéktípusok ténylegesen képesek a `null` érték tárolására.

![get_es_set.png](../kepek/get_es_set.png)
