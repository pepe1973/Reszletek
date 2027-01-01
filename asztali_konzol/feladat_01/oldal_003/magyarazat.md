### **A kód magyarázata**

```csharp
using StreamReader sr = new(filenev, Encoding.UTF8);
```

A kód létrehoz egy `StreamReader` objektumot, amelynek segítségével szöveges fájlból olvashatunk be adatokat.

- `using`: biztosítja, hogy a fájl olvasásához használt erőforrás a használat végén automatikusan felszabaduljon.
- `StreamReader`: szöveges fájlok olvasására szolgáló osztály.
- `sr`: a létrehozott objektum neve.
- `new(filenev, Encoding.UTF8)`: létrehozza az objektumot a megadott fájlnévvel és UTF-8 karakterkódolással.
- `filenev`: a beolvasandó fájl neve vagy elérési útvonala.
- `Encoding.UTF8`: meghatározza a fájl karakterkódolását.

### **A using direktíva**

A C# nyelvben a `using` két fontos formában használható.

**1. using direktíva (névtér használata)**

Egy névtér elemeinek elérését teszi lehetővé anélkül, hogy minden alkalommal ki kellene írni a teljes névteret.

```csharp
using System.IO;
using System.Text;
```

**2. using deklaráció (erőforrás-kezelés)**

A `using` deklaráció biztosítja, hogy az objektum a hatókörének végén automatikusan felszabaduljon.

```csharp
using StreamReader sr = new(filenev, Encoding.UTF8);
```

Ebben az esetben a fájl bezárása automatikusan megtörténik, amikor a program elhagyja az aktuális hatókört.

**A lényeg:** A `using` direktíva névterek használatát teszi egyszerűbbé, a `using` deklaráció pedig automatikus erőforrás-felszabadítást biztosít.
