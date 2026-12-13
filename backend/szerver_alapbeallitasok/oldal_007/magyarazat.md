### **A kód magyarázata**

```text
PORT=3600
MONGO_DB=mongodb+srv://(név):(jelszó)@legocluster.mwsessc.mongodb.net/LegoFigures
```

A kódrészlet a backend alkalmazás működéséhez szükséges környezeti változókat tartalmazza.

- **PORT:** A Node.js szerver által használt portszám. Ebben az esetben a szerver a 3600-as porton fogadja a kéréseket.
- **MONGO_DB:** A MongoDB adatbázishoz történő csatlakozáshoz szükséges kapcsolati karakterlánc (connection string). Tartalmazza az adatbázis-kiszolgáló címét, a felhasználónevet, a jelszót és az adatbázis nevét.

### **A .env állomány**

A `.env` egy egyszerű szöveges állomány, amelyben a projekt működéséhez szükséges környezeti változókat tároljuk.

Segítségével elkülöníthetjük a programkódot a változó konfigurációs adatoktól, például a portszámtól és az adatbázis-kapcsolati adatoktól.

A `.env` állományt általában nem töltjük fel a Git verziókezelő rendszerbe, mert bizalmas adatokat, például jelszavakat is tartalmazhat.

### **Környezeti változók (Environment Variables)**

A környezeti változók olyan név-érték párok, amelyek a program futtatási környezetének beállításait tárolják.

Segítségükkel anélkül módosíthatjuk a program működéséhez szükséges beállításokat, hogy a forráskódot át kellene írnunk.

Például:

- `PORT`: A szerver portszáma.
- `MONGO_DB`: Az adatbázis-kapcsolati karakterlánc.

### **A process.env objektum**

A `process.env` a Node.js beépített objektuma, amelyen keresztül elérhetjük a program számára rendelkezésre álló környezeti változókat.

A `.env` állományban meghatározott változókat a `dotenv` npm csomag segítségével tölthetjük be ebbe az objektumba.

Például:

```js
require('dotenv').config();

const PORT = process.env.PORT;
const MONGO_DB = process.env.MONGO_DB;
```

A `process.env.PORT` segítségével lekérhetjük a portszámot, a `process.env.MONGO_DB` segítségével pedig az adatbázis-kapcsolati karakterláncot.

**Fontos:** A környezeti változók értékei alapértelmezés szerint szöveges (string) típusúak, ezért ha például számként szeretnénk használni a portszámot, szükség esetén át kell alakítanunk.
