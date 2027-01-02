### **A kód magyarázata**

```csharp
public static void TematikaFelsorol()
{
    Console.WriteLine("2.Feladat: ");

    foreach (string tematika in TematikaLista)
    {
        Console.WriteLine($"\t{tematika}");
    }
}
```

A `TematikaFelsorol()` metódus kiírja a `TematikaLista` listában tárolt összes LEGO-tematikát a konzolra.

- `Console.WriteLine()`: kiírja a feladat megnevezését.
- `foreach`: végigjárja a lista összes elemét.
- `string tematika`: az aktuális listaelem szöveges változója.
- `\t`: tabulátorral beljebb kezdi a kiírást.
- `Console.WriteLine()`: kiírja az aktuális tematikát.
