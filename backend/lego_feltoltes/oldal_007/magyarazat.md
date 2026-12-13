### **A kód magyarázata**

```js
await newLegoFigure.save();
```

A `.save()` metódus segítségével elmentjük az új LEGO-figura dokumentumot a MongoDB-adatbázisba.

Az `await` megvárja, amíg az adatbázis-művelet befejeződik, mielőtt a program továbblépne a következő utasításra.

### **A save() függvény magyarázata**

A Mongoose `.save()` metódusa egy dokumentum adatbázisba történő mentésére szolgál.

- Új dokumentum esetén létrehozza és elmenti a rekordot.
- Már létező dokumentum esetén elmenti annak módosításait.
- Promise objektumot ad vissza, ezért aszinkron módon, `await` használatával is meghívható.

A `.save()` sikeres végrehajtása után a dokumentum megtalálható a MongoDB megfelelő kollekciójában.
