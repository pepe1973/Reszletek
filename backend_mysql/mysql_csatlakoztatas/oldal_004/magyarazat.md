### **A kód magyarázata**

```javascript
module.exports = pool;
```

Az utasítás segítségével exportáljuk a `pool` változóban tárolt MySQL-kapcsolatpoolt, így más JavaScript-fájlokból is elérhetővé és felhasználhatóvá válik.

### **A module.exports magyarázata**

A `module.exports` a Node.js CommonJS modulrendszerének része. Segítségével egy JavaScript-fájlban létrehozott változót, függvényt vagy objektumot exportálhatunk, hogy más fájlokban is felhasználhassuk.

**Példa az importálásra:**

```javascript
const pool = require('./utils/dbConnection.js');
```

A `require()` betölti a `dbConnection.js` fájl által exportált értéket, amely ebben az esetben a MySQL-kapcsolatpool.
