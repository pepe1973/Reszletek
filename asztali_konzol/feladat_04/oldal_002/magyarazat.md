### **A kód magyarázata**

```csharp
foreach (LegoFigure figure in LegoLista)
{
    if (figure.VanE && figure.EladottDarabszam != 0)
    {
        int? osszEladas = figure.Ar * figure.EladottDarabszam;
        Console.WriteLine($"\t{figure.Nev,-20} | {figure.OsszesDarabszam,-10} | {figure.EladottDarabszam,-8} | {osszEladas,10}Ft");
    }
}
```

A `foreach` ciklus végigjárja a LEGO-figurák listáját, és elkészíti az értékesítési statisztika sorait.

- `foreach`: végigjárja a `LegoLista` összes elemét.
- `if (figure.VanE && figure.EladottDarabszam != 0)`: csak a készleten lévő és már eladott figurákat veszi figyelembe.
- `&&`: logikai ÉS operátor, mindkét feltételnek teljesülnie kell.
- `int? osszEladas`: nullable egész szám típusú változó, amely az összes eladás értékét tárolja.
- `figure.Ar * figure.EladottDarabszam`: kiszámítja az adott figura eladásából származó bevételt.
- `Console.WriteLine()`: kiírja a figura nevét, teljes darabszámát, eladott darabszámát és az eladások összértékét.

**Formázott kiíratás:**

- `-20`: 20 karakter széles, balra igazított mező.
- `-10`: 10 karakter széles, balra igazított mező.
- `-8`: 8 karakter széles, balra igazított mező.
- `10`: 10 karakter széles, jobbra igazított mező.
- `Ft`: a kiírt összeg után megjeleníti a pénznemet.

**A cél:** áttekinthető értékesítési statisztika készítése a készleten lévő, már értékesített LEGO-figurákról.
