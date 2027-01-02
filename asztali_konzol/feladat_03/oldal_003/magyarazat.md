### **A kód magyarázata**

```csharp
public static void SzelsoertekSzamol()
{
    Console.WriteLine("3.Feladat: ");
    Console.WriteLine("\tLegolcsóbb Lego figurák: ");

    var legolcsobbak = from figure in LegoLista
                       where figure.Ar == Legolcsobb
                       select figure;
}
```

A `SzelsoertekSzamol()` metódus LINQ-lekérdezéssel kiválasztja a LEGO-listából a legolcsóbb figurákat.

- `Console.WriteLine()`: kiírja a feladat megnevezését.
- `var legolcsobbak`: a lekérdezés eredményét tároló változó.
- `from figure in LegoLista`: végigvizsgálja a `LegoLista` elemeit.
- `where figure.Ar == Legolcsobb`: kiválasztja azokat a figurákat, amelyek ára megegyezik a legalacsonyabb árral.
- `select figure`: visszaadja a feltételnek megfelelő figurákat.

**A cél:** megkeresni a LEGO-listában a legolcsóbb árú figurákat. A lekérdezés eredményét a kód jelenlegi formájában még nem írja ki a konzolra.
