### **A kód magyarázata**

```csharp
using LegoKonzol;

LegoFigure.ListaFeltolt("lego_figurak.txt");
LegoFigure.LegofiguraSzamol();
LegoFigure.TematikaFelsorol();
LegoFigure.SzelsoertekSzamol();

Console.ReadKey(true);
```

A program betölti a LEGO-figurák adatait, majd meghívja az egyes feladatokat megvalósító metódusokat.

- `using LegoKonzol;`: elérhetővé teszi a `LegoKonzol` névtér osztályait.
- `ListaFeltolt()`: betölti a figurák adatait a szöveges fájlból.
- `LegofiguraSzamol()`: megszámolja és kiírja a LEGO-figurák számát.
- `TematikaFelsorol()`: felsorolja a különböző LEGO-tematikákat.
- `SzelsoertekSzamol()`: megkeresi és kiírja a legolcsóbb és legdrágább LEGO-figurák nevét.
- `Console.ReadKey(true)`: megvárja egy billentyű lenyomását, de nem jeleníti meg a lenyomott billentyűt a konzolon.
