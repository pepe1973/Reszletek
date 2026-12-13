### **A kód magyarázata**

```js
module.exports = LegoFigureModel;
```

- `module.exports`: a CommonJS modulrendszerben ezzel határozhatjuk meg, hogy mit szeretnénk exportálni az adott JavaScript-fájlból.
- `LegoFigureModel`: az exportált Mongoose modell.
- Az utasítás lehetővé teszi, hogy más JavaScript-fájlokban is felhasználhassuk a modellt.

### **A module.exports**

A `module.exports` a Node.js CommonJS modulrendszerének része. Segítségével függvényeket, objektumokat, változókat vagy osztályokat tehetünk elérhetővé más fájlok számára.

**Exportálás:**

```js
// LegoFigureModel.js
module.exports = LegoFigureModel;
```

**Importálás:**

```js
// server.js
const LegoFigureModel = require('./models/LegoFigureModel.js');
```

Így a `server.js` fájlban is használhatjuk a másik fájlban létrehozott Mongoose modellt.
