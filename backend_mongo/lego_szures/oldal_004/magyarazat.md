### **A kód magyarázata**

```javascript
const legoFigurak = await LegoFigureModel.find({ ar: { $gte: ar } });
```

- A `LegoFigureModel.find()` lekérdezi az adatbázisból azokat a LEGO figurákat, amelyek megfelelnek a megadott feltételnek.
- Az `ar` a LEGO figurák árát tároló mező.
- A `$gte` operátor meghatározza a szűrési feltételt.
- Az `ar` változó tartalmazza azt az árértéket, amelyhez viszonyítjuk a figurák árát.
- Az `await` megvárja az adatbázis-lekérdezés befejezését.
- A `legoFigurak` változó eltárolja a lekérdezés eredményét.

### **A $gte operátor**

A `$gte` a MongoDB egyik összehasonlító operátora. Jelentése: _Greater Than or Equal_, vagyis nagyobb vagy egyenlő.

A megadott értéknél nagyobb vagy azzal megegyező értékeket választja ki.

**Példa:**

```javascript
{
    ar: {
        $gte: 10000;
    }
}
```

Ez a feltétel azokat a LEGO figurákat választja ki, amelyek ára legalább 10 000, vagyis 10 000 vagy annál magasabb.
