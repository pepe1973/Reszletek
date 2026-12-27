### **A kód magyarázata**

```js
const LegoFigureModel = require('./models/LegoFigureModel.js');
```

A `require()` függvény segítségével betöltjük a `./models/` mappában található `LegoFigureModel.js` fájlt.

A fájl által exportált modellt a `LegoFigureModel` változóban tároljuk, így a program további részeiben elérhetjük és használhatjuk a Mongoose-modellt az adatbázis-műveletekhez.

- `require()` – modul vagy fájl betöltése.
- `./models/` – a jelenlegi könyvtár `models` almappája.
- `LegoFigureModel` – a betöltött és exportált modell.
