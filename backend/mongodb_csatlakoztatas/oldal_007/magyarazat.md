### **A kód magyarázata**

```js
module.exports = dbConnect;
```

- A `module.exports` segítségével elérhetővé tesszük az adott JavaScript-fájlban létrehozott modult más fájlok számára.
- A `dbConnect` az a függvény, amelyet exportálni szeretnénk.
- Más fájlokban a `require()` segítségével tölthetjük be és használhatjuk a függvényt.

### **Mi az a&#x20;**`module.exports`**?**

A `module.exports` a Node.js CommonJS modulrendszerének része. Segítségével egy JavaScript-fájlban létrehozott változót, függvényt, objektumot vagy osztályt tehetünk elérhetővé más fájlok számára.

- Egy fájlból több különböző elemet is exportálhatunk egy objektum segítségével.
- Az exportált elemeket egy másik fájlban a `require()` utasítással importálhatjuk.

**Példa a betöltésre:**

```js
const dbConnect = require('./utils/dbConnect.js');
```

**Röviden:** a `module.exports` lehetővé teszi, hogy a Node.js alkalmazás különböző JavaScript-fájljai megosszák egymással a létrehozott függvényeket és egyéb programozási elemeket.
