### **A kód magyarázata**

```csharp
var koztesErtekek = from figure in LegoLista
                    where figure.Magassag >= minErtek && figure.Magassag <= maxErtek
                    select figure;
```

A LINQ-lekérdezés kiválasztja a LEGO-listából azokat a figurákat, amelyek magassága a megadott minimum- és maximumérték közé esik.

- `var koztesErtekek`: a lekérdezés eredményét tároló változó.
- `from figure in LegoLista`: végigvizsgálja a LEGO-figurák listáját.
- `where`: megadja a szűrés feltételét.
- `figure.Magassag >= minErtek`: a figura magassága legalább akkora, mint a minimumérték.
- `&&`: logikai ÉS operátor, mindkét feltételnek teljesülnie kell.
- `figure.Magassag <= maxErtek`: a figura magassága legfeljebb akkora, mint a maximumérték.
- `select figure`: kiválasztja és visszaadja a feltételeknek megfelelő LEGO-figurákat.

**A cél:** a LEGO-figurák szűrése a felhasználó által megadott magasságtartomány alapján.
