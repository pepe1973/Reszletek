### **A kód magyarázata**

```js
const dotenv = require('dotenv');
dotenv.config();
```

Az első sor betölti a `dotenv` npm csomagot, és a `dotenv` nevű változóhoz rendeli.

A második sor meghívja a `config()` metódust, amely beolvassa a projekt `.env` állományát, és annak környezeti változóit betölti a Node.js `process.env` objektumába.

### **A dotenv npm csomag**

A **dotenv** egy Node.js npm csomag, amely lehetővé teszi, hogy a projekt beállításait és környezeti változóit egy külön `.env` állományban tároljuk.

Segítségével elkülöníthetjük a programkódot a konfigurációs adatoktól, például:

- a szerver portszámától (`PORT`);
- az adatbázis-kapcsolati karakterlánctól (`MONGO_DB`);
- egyéb alkalmazásbeállításoktól.

### **A dotenv konfigurálása**

A `dotenv` alapértelmezés szerint a projekt gyökérkönyvtárában található `.env` állományt olvassa be.

A `config()` metódus több beállítási lehetőséget is biztosít.

**1. Alapértelmezett konfiguráció:**

```
dotenv.config();
```

Beolvassa a projekt gyökérkönyvtárában található `.env` állományt.

**2. Egyedi állomány megadása:**

```
dotenv.config({ path: './config/.env' });
```

A `path` tulajdonsággal megadhatjuk, hogy a `.env` állomány melyik könyvtárban található.

**3. Több konfigurációs állomány használata:**

```
dotenv.config({
    path: ['.env.local', '.env']
});
```

Lehetővé teszi több környezeti állomány megadását. Az elsőként betöltött állományban szereplő változók elsőbbséget élveznek az alapértelmezett beállításokkal szemben.

**Fontos:** A `dotenv.config()` hívást célszerű a program elején végrehajtani, még azelőtt, hogy a `process.env` objektumból kiolvasnánk a `.env` állományban meghatározott változókat.

![kep_001.png](../kepek/kep_001.png)
