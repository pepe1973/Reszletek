### **A kód magyarázata**

```js
const LegoFigureModel = mongoose.model('legofigure', legoFigureScheme);
```

- `mongoose.model()`: létrehoz egy Mongoose modellt a megadott séma alapján.
- `'legofigure'`: a modell neve, amely alapján a Mongoose meghatározza a MongoDB-ben használandó kollekció nevét (alapértelmezés szerint többes számú alakot használ).
- `legoFigureScheme`: a modellhez rendelt séma, amely meghatározza a dokumentumok felépítését.
- `LegoFigureModel`: az elkészült modell, amelyen keresztül adatbázis-műveleteket végezhetünk.

### **A Mongoose modellek**

A **Mongoose modell** egy JavaScript-osztályszerű eszköz, amely a MongoDB-kollekció dokumentumainak kezelésére szolgál.

Segítségével többek között:

- Új dokumentumokat hozhatunk létre.
- Dokumentumokat menthetünk az adatbázisba.
- Meglévő adatokat kérdezhetünk le.
- Dokumentumokat módosíthatunk.
- Dokumentumokat törölhetünk.

**Példa egy új LEGO-figura mentésére:**

```js
const ujFigura = new LegoFigureModel({
    magyarNev: 'Rendőr',
    angolNev: 'Police Officer',
    ar: 2500,
});

await ujFigura.save();
```

**A séma és a modell kapcsolata:**

- **Schema:** meghatározza, hogyan épüljön fel egy dokumentum.
- **Model:** lehetővé teszi a dokumentumok kezelését a MongoDB-adatbázisban.
