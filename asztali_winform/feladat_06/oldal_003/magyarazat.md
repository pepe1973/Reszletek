### **A kód magyarázata**

```csharp
foreach (LegoFigure figure in LegoLista)
{
    if (figure.Tematika == tematika)
    {
        kiir += $"{figure.Nev}\r\n";
    }
}
```

A `foreach` ciklus végigjárja a LEGO-figurák listáját, és kiválasztja azokat, amelyek tematikája megegyezik a ComboBoxban kiválasztott tematikával.

- `foreach`: végigjárja a `LegoLista` összes elemét.
- `LegoFigure figure`: az aktuális LEGO-figurát tároló változó.
- `if (figure.Tematika == tematika)`: ellenőrzi, hogy a figura tematikája megegyezik-e a kiválasztott tematikával.
- `kiir +=`: hozzáfűzi a figura nevét a `kiir` változóhoz.
- `\r\n`: sortörést helyez el a szövegben.

**A cél:** összegyűjteni a kiválasztott tematikához tartozó LEGO-figurák neveit, hogy később megjeleníthessük őket a TextBox vezérlőelemben.
