### **A kód magyarázata**

```csharp
// Példányszintű adattagok (mezők)
private int osszesDarabszam;
private int eladottDarabszam;
```

A kód két egész szám típusú mezőt hoz létre, amelyek az osztály objektumainak adatait tárolják.

- `osszesDarabszam`: az összes rendelkezésre álló darabszámot tárolja.
- `eladottDarabszam`: az eladott darabok számát tárolja.
- `private`: a mezők csak az adott osztályon belül érhetők el.
- `int`: egész szám típusú adatot tárol.

### **A példányszintű mezők**

A példányszintű mezők (instance fields) az osztályon belül, de a metódusokon kívül deklarált változók.

Minden létrehozott objektum saját példányszintű mezőkkel rendelkezik, ezért az egyik objektumban tárolt érték nem módosítja automatikusan egy másik objektum mezőinek értékét.

**Példa:**

```csharp
LegoFigure figura1 = new LegoFigure();
LegoFigure figura2 = new LegoFigure();
```

A `figura1` és a `figura2` objektumok egymástól függetlenül tárolják a saját `osszesDarabszam` és `eladottDarabszam` értékeiket.

![peldanyszintu.png](../kepek/peldanyszintu.png)
