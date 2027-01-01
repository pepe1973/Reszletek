### **A kód magyarázata**

```csharp
public static void ListaFeltolt(string filenev)
{

}
```

A kód egy `ListaFeltolt` nevű statikus metódust hoz létre, amelynek feladata egy lista feltöltése egy állományból beolvasott adatokkal.

- `public`: a metódus más osztályokból is elérhető.
- `static`: a metódus az osztályhoz tartozik, objektum létrehozása nélkül is meghívható.
- `void`: a metódus nem ad vissza értéket.
- `ListaFeltolt`: a metódus neve.
- `string filenev`: a metódus egy szöveges paraméterként megkapja a beolvasandó fájl nevét.

### **A using System.IO névtér**

A `System.IO` névtér a fájlokkal és könyvtárakkal kapcsolatos műveletek elvégzéséhez szükséges osztályokat és metódusokat tartalmazza.

Segítségével például:

- Fájlokat olvashatunk be.
- Fájlokat hozhatunk létre.
- Fájlokba írhatunk adatokat.
- Fájlokat másolhatunk és törölhetünk.
- Könyvtárakat kezelhetünk.

**Példa:**

```csharp
using System.IO;
```

Néhány gyakran használt osztály:

| Osztály        | Feladata                             |
| -------------- | ------------------------------------ |
| `File`         | Fájlok kezelése.                     |
| `Directory`    | Könyvtárak kezelése.                 |
| `StreamReader` | Szöveges fájlok olvasása.            |
| `StreamWriter` | Szöveges fájlok írása.               |
| `Path`         | Fájl- és könyvtárútvonalak kezelése. |

**A lényeg:** A `using System.IO;` segítségével elérhetővé válnak a fájlkezeléshez szükséges osztályok, így például a LEGO figurák adatait tartalmazó `.txt` állomány is beolvasható.
