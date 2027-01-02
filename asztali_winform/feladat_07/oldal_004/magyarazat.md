### **A kód magyarázata**

```csharp
string kiir = "";

foreach (LegoFigure figure in koztesErtekek)
{
    kiir += $"{figure.Nev}\r\n";
}

if (kiir.Length == 0)
{
    MagassagTbox.Text = "Nincs ilyen figura!";
}
else
{
    MagassagTbox.Text = kiir;
}
```

A kód végigjárja a magasság alapján szűrt LEGO-figurákat, összegyűjti a nevüket, majd megjeleníti az eredményt a TextBox vezérlőelemben.

- `string kiir = ""`: létrehoz egy üres szöveges változót.
- `foreach`: végigjárja a `koztesErtekek` lekérdezés eredményét.
- `kiir +=`: hozzáfűzi az aktuális figura nevét a szöveghez.
- `\r\n`: sortörést helyez el a nevek között.
- `kiir.Length`: megadja a szöveg hosszát.
- `if (kiir.Length == 0)`: ellenőrzi, hogy üres maradt-e az eredmény.
- `MagassagTbox.Text`: megjeleníti a találatokat, vagy a „Nincs ilyen figura!” üzenetet.

**A cél:** a megadott magasságtartományba eső LEGO-figurák nevének megjelenítése, illetve találat hiányában figyelmeztető üzenet kiírása.
