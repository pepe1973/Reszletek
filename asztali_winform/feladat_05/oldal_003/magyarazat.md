### **A kód magyarázata**

```csharp
foreach (LegoFigure item in LegoLista)
{
    ListViewItem lvi = new(item.Nev);
    lvi.SubItems.Add(item.Ar.ToString());
    lvi.SubItems.Add(item.Tematika);
    lvi.SubItems.Add(item.Magassag.ToString());
    lvi.SubItems.Add(item.VanE.ToString());
    lvi.SubItems.Add(item.OsszesDarabszam.ToString());
    lvi.SubItems.Add(item.EladottDarabszam.ToString());
    LegokLv.Items.Add(lvi);
}
```

A `foreach` ciklus végigjárja a `LegoLista` elemeit, és a LEGO-figurák adatait megjeleníti a `LegokLv` nevű ListView vezérlőelemben.

- `foreach`: végigjárja a LEGO-figurák listáját.
- `ListViewItem lvi = new(item.Nev)`: létrehoz egy új listaelemet, amelynek első oszlopába a figura neve kerül.
- `SubItems.Add()`: hozzáadja a további adatokat az új listaelem oszlopaihoz.
- `ToString()`: szöveggé alakítja a számokat és a logikai értékeket.
- `LegokLv.Items.Add(lvi)`: hozzáadja az elkészített listaelemet a ListView vezérlőelemhez.

**A cél:** a LEGO-figurák adatainak táblázatos megjelenítése a Windows Forms alkalmazásban.

**Fontos:** a ListView vezérlőelem `View` tulajdonságát `Details` értékre kell állítani, és az oszlopokat előzetesen létre kell hozni a megfelelő fejlécekkel.
