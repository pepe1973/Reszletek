### **A kód magyarázata**

```csharp
// Statikus (osztályszintű) adattagok
public static readonly List<LegoFigure> LegoLista = [];
```

A kód létrehoz egy `LegoLista` nevű, LEGO figurákat tároló listát.

- `public`: a lista más osztályokból is elérhető.
- `static`: a lista osztályszintű, ezért nem kell objektumot létrehozni az eléréséhez.
- `readonly`: a mezőnek adott referencia csak egyszer, a deklaráláskor vagy a konstruktorban állítható be.
- `List<LegoFigure>`: olyan lista, amely `LegoFigure` típusú objektumokat tárol.
- `LegoLista`: a lista neve.
- `[]`: létrehoz egy üres listát.

### **A static módosító**

A `static` módosító azt jelenti, hogy az adattag nem egy adott objektumhoz, hanem magához az osztályhoz tartozik.

**Példa:**

```csharp
LegoFigure.LegoLista.Add(figura1);
```

A lista közvetlenül az osztály nevével elérhető, nem szükséges hozzá objektumot létrehozni.

Minden objektum ugyanazt a közös statikus listát használja.

### **A readonly módosító**

A `readonly` módosító azt biztosítja, hogy a mező értékét (jelen esetben a lista referenciáját) a deklarálás után ne lehessen másik objektumra cserélni.

**Fontos különbség:**

```csharp
LegoLista.Add(figura1); // Engedélyezett
LegoLista.Add(figura2); // Engedélyezett

LegoLista = []; // Nem engedélyezett
```

A lista elemei tehát módosíthatók, új elemek adhatók hozzá és elemek törölhetők, de maga a lista referenciája nem cserélhető le.

### **A static és readonly közötti különbség**

| Módosító   | Jelentése                                                               |
| ---------- | ----------------------------------------------------------------------- |
| `static`   | Az adattag az osztályhoz tartozik, közös az objektumok között.          |
| `readonly` | A mező referenciája vagy értéke az inicializálás után nem állítható át. |

**A lényeg:** A `static` közös, osztályszintű listát hoz létre, a `readonly` pedig megakadályozza, hogy a lista referenciáját egy másik listára cseréljük.

### **A példányszintű és az osztályszintű változók közötti különbség**

C# nyelvben a változók lehetnek példányszintűek vagy osztályszintűek. A legfontosabb különbség, hogy melyik objektumhoz tartoznak, illetve hogyan érhetők el.

**1. Példányszintű változók (Instance Variables)**

A példányszintű változók az osztály egy-egy objektumához tartoznak.

- Minden objektum saját értékkel rendelkezik.
- Az egyik objektum változóinak módosítása nem változtatja meg a másik objektum értékeit.
- Nem használhatók az osztály nevével, objektum nélkül.

```csharp
private int osszesDarabszam;
private int eladottDarabszam;
```

**2. Osztályszintű változók (Static Variables)**

Az osztályszintű változók magához az osztályhoz tartoznak, nem az egyes objektumokhoz.

- Egyetlen közös példányuk van.
- Minden objektum ugyanazt az értéket használja.
- Az osztály nevével, objektum létrehozása nélkül is elérhetők.

```csharp
public static readonly List<LegoFigure> LegoLista = [];
```

### **Összehasonlítás**

| Példányszintű                        | Osztályszintű                      |
| ------------------------------------ | ---------------------------------- |
| Egy objektumhoz tartozik.            | Az osztályhoz tartozik.            |
| Minden objektumnak saját értéke van. | Minden objektum közösen használja. |
| Objektumon keresztül érhető el.      | Osztálynéven keresztül érhető el.  |
| Nem használ `static` módosítót.      | `static` módosítót használ.        |

**A lényeg:** A példányszintű változó minden objektumnál külön értéket tárol, az osztályszintű változóból pedig egy közös példány létezik, amelyet az osztály összes objektuma használhat.

![peldanyszintu.png](../kepek/peldanyszintu.png)
