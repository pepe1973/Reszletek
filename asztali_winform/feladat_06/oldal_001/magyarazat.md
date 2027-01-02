### **A kód magyarázata**

```csharp
private void TematikaCbox_SelectedIndexChanged(object sender, EventArgs e)
{

}
```

A `TematikaCbox_SelectedIndexChanged()` eseménykezelő metódus akkor fut le, amikor a felhasználó megváltoztatja a ComboBoxban kiválasztott elemet.

- `private`: a metódus csak az adott osztályon belül érhető el.
- `sender`: arra a vezérlőelemre hivatkozik, amely kiváltotta az eseményt.
- `EventArgs e`: az eseményhez kapcsolódó adatokat tartalmazza.
- `SelectedIndexChanged`: a kiválasztott elem megváltozásakor bekövetkező esemény.

**A cél:** lehetőséget biztosít arra, hogy a kiválasztott tematika alapján például szűrjük és megjelenítsük a LEGO-figurákat.
