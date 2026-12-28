### **A kód magyarázata**

```javascript
const legoFigurak = await LegoFigureModel.find({});
```

- A `LegoFigureModel` a LEGO figurák MongoDB-adatbázisbeli kollekciójához tartozó Mongoose-modell.
- A `.find({})` lekérdezi a kollekcióban található összes dokumentumot.
- Az üres objektum (`{}`) azt jelenti, hogy nem adunk meg szűrési feltételt, ezért minden dokumentumot lekérdezünk.
- Az `await` megvárja az adatbázis-lekérdezés befejezését.
- A `const legoFigurak` változó eltárolja a lekérdezés eredményét, amely egy tömb.

**A működés lényege:** A kód lekéri az összes LEGO figurát a MongoDB-adatbázisból, és az eredményt a `legoFigurak` változóban tárolja.
