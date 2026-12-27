### **A kód magyarázata**

```js
const newLegoFigure = new LegoFigureModel({
    magyarNev,
    angolNev,
    ar,
    magyarMegjegyzes,
    angolMegjegyzes,
    penznem,
    kep,
});
```

A `new` operátor segítségével létrehozunk egy új példányt a `LegoFigureModel` Mongoose-modellből.

Az objektumban átadjuk az új LEGO-figura adatait, amelyeket korábban a `req.body` objektumból emeltünk ki.

Az elkészült dokumentumot a `newLegoFigure` változóban tároljuk, így a későbbiekben például a `.save()` metódussal elmenthetjük az adatbázisba.

**Fontos:** Az objektum rövidített tulajdonságmegadást (property shorthand) használ. Például a `magyarNev` röviden ugyanazt jelenti, mint a `magyarNev: magyarNev`.

### **A property shorthand magyarázata**

A JavaScriptben a _property shorthand_ (rövidített tulajdonságmegadás) lehetővé teszi, hogy egy objektum létrehozásakor elhagyjuk az értékkel megegyező nevű változóhoz tartozó kettőspontot és értékmegadást.

**Hagyományos megadás:**

```js
const figura = {
    magyarNev: magyarNev,
    angolNev: angolNev,
    ar: ar,
};
```

**Rövidített megadás:**

```js
const figura = {
    magyarNev,
    angolNev,
    ar,
};
```

A két megoldás teljesen azonos eredményt ad. A rövidített forma egyszerűbb és áttekinthetőbb kódot eredményez.
