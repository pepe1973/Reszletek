### **A kód magyarázata**

```js
await LegoFigureModel.findByIdAndDelete({ _id: id });
```

**Magyarázat:**

- `findByIdAndDelete()`: Megkeresi az adatbázisban az adott azonosítóval rendelkező LEGO-figurát, majd törli azt.
- `_id: id`: A törlendő dokumentum egyedi MongoDB-azonosítóját adja meg.
- `await`: Megvárja, amíg az adatbázis-művelet befejeződik.

**Fontos:** Ha a megadott azonosítóhoz nem tartozik dokumentum, a metódus `null` értékkel tér vissza.
