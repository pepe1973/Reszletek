### **A kód magyarázata**

```csharp
public LegoFigure(...)
{
    // A konstruktor többi utasítása
    if (!TematikaLista.Contains(this.Tematika)) TematikaLista.Add(this.Tematika);
}
```

A konstruktor ellenőrzi, hogy az új LEGO figura tematikája szerepel-e már a `TematikaLista` listában.

- `Contains()`: megvizsgálja, hogy a lista tartalmazza-e az adott tematikát.
- `!`: a feltétel megfordítása, vagyis akkor igaz, ha a tematika még nem szerepel a listában.
- `Add()`: hozzáadja az új tematikát a listához.

**A cél:** minden tematika csak egyszer szerepeljen a listában, így elkerülhetők a duplikált értékek.
