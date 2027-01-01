### **A kód magyarázata**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace LegoKonzol
{
    public class LegoFigure
    {

    }
}
```

A kód létrehoz egy `LegoFigure` nevű osztályt a `LegoKonzol` névtéren belül.

- `using System;`: lehetővé teszi a System névtér elemeinek használatát.
- `using System.Collections.Generic;`: általános típusú gyűjtemények használatát teszi lehetővé.
- `using System.Linq;`: lekérdezési és adatelemzési műveleteket biztosít.
- `using System.Text;`: szövegkezelési funkciókat biztosít.
- `namespace LegoKonzol`: létrehozza a `LegoKonzol` névteret.
- `public class LegoFigure`: létrehozza a `LegoFigure` nevű, nyilvánosan elérhető osztályt.

### **A névterek (namespace)**

A névtér az osztályok, struktúrák és egyéb programozási elemek logikai csoportosítására szolgál.

Segítségével rendszerezettebbé tehetjük a programot, valamint elkerülhetjük az azonos nevű osztályok közötti névütközéseket.

Például:

```csharp
namespace LegoKonzol
{
    public class LegoFigure
    {

    }
}
```

A `LegoFigure` osztály teljes neve: `LegoKonzol.LegoFigure`.

### **Az internal és public módosítók közötti különbség**

Mindkettő hozzáférési módosító, amely meghatározza, hogy a program különböző részeiből elérhető-e az adott osztály vagy más programozási elem.

| Módosító   | Jelentése                                                           |
| ---------- | ------------------------------------------------------------------- |
| `public`   | Bárhonnan elérhető, ahol a hozzáférés egyéb feltételei teljesülnek. |
| `internal` | Csak ugyanazon assembly-n (összeállításon) belül érhető el.         |

**Példa:**

```csharp
public class LegoFigure
{

}

internal class LegoData
{

}
```

- A `LegoFigure` osztály más assembly-ből is elérhető, ha az assembly hivatkozik az adott projektre.
- A `LegoData` osztály csak ugyanazon assembly-n belül használható.

**Fontos:** C# esetén az osztályok alapértelmezett hozzáférési módosítója névtéren belül az `internal`, ha nem adunk meg más módosítót.
