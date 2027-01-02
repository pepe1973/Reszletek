### **A kód magyarázata**

```csharp
foreach (LegoFigure figure in legolcsobbak)
{
    Console.WriteLine($"\t{figure.Nev}");
}
```

A `foreach` ciklus végigjárja a `legolcsobbak` lekérdezés eredményét, és kiírja a legolcsóbb LEGO-figurák nevét.

- `foreach`: végigjárja a lekérdezés eredményének összes elemét.
- `LegoFigure figure`: az aktuális LEGO-figura változója.
- `legolcsobbak`: a legolcsóbb figurákat tartalmazó lekérdezés eredménye.
- `figure.Nev`: az aktuális figura nevét adja vissza.
- `\t`: tabulátorral beljebb kezdi a kiírást.
