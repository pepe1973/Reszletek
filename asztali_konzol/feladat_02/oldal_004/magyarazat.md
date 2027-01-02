### **A kód magyarázata**

```csharp
using LegoKonzol;

LegoFigure.ListaFeltolt("lego_figurak.txt");
LegoFigure.LegofiguraSzamol();
LegoFigure.TematikaFelsorol();

Console.ReadKey(true);
```

A program betölti a LEGO-figurák adatait, majd végrehajtja a feladatokhoz tartozó metódusokat.

- `using LegoKonzol;`: elérhetővé teszi a `LegoKonzol` névtérben található osztályokat.
- `ListaFeltolt()`: betölti a figurák adatait a `lego_figurak.txt` fájlból.
- `LegofiguraSzamol()`: megszámolja és kiírja a LEGO-figurák számát.
- `TematikaFelsorol()`: felsorolja a különböző LEGO-tematikákat.
- `Console.ReadKey(true)`: megvárja egy billentyű lenyomását, de a lenyomott billentyűt nem jeleníti meg a konzolon.
