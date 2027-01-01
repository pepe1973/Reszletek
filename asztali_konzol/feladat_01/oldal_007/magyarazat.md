### **A kód**

```csharp
using LegoKonzol;

LegoFigure.ListaFeltolt("lego_figurak.txt");
LegoFigure.LegofiguraSzamol();

Console.ReadKey(true);
```

### **A kód magyarázata**

- `using LegoKonzol;` – Elérhetővé teszi a `LegoKonzol` névtérben található osztályokat, így nem kell minden alkalommal kiírni a teljes névteret.
- `LegoFigure.ListaFeltolt("lego_figurak.txt");` – Meghívja a `ListaFeltolt()` statikus metódust, amely beolvassa a LEGO figurák adatait a megadott szöveges állományból, és feltölti a listát.
- `LegoFigure.LegofiguraSzamol();` – Meghívja a `LegofiguraSzamol()` metódust, amely kiírja a LEGO figurák számát.
- `Console.ReadKey(true);` – Megvárja egy billentyű lenyomását, de a lenyomott karaktert nem jeleníti meg a konzolon.

A program először beolvassa a LEGO figurák adatait, majd megjeleníti a figurák számát, végül megvárja a felhasználó billentyűleütését.
