### **A kód magyarázata**

```js
const dbConnect = require('./utils/dbConnection.js');
const PORT = process.env.PORT || 3600;
```

- `require('./utils/dbConnection.js')`: betölti a `dbConnection.js` fájlból exportált adatbázis-kapcsolódási függvényt.
- `dbConnect`: ebben a változóban érhető el a betöltött függvény, amelyet később az adatbázis-kapcsolat létrehozására használhatunk.
- `process.env.PORT`: kiolvassa a `.env` fájlban megadott `PORT` környezeti változó értékét.
- `|| 3600`: ha a `PORT` értéke nincs megadva, akkor a szerver alapértelmezett portja 3600 lesz.

### **A portok**

A port egy számmal azonosított kommunikációs végpont, amelyen keresztül egy számítógépen futó program hálózati kapcsolatokat fogad.

- Egy IP-cím azonosítja a számítógépet a hálózaton.
- A portszám az adott számítógépen futó szolgáltatást vagy alkalmazást különbözteti meg.
- Egy Node.js szerver például a 3600-as porton fogadhat HTTP-kéréseket.

**Gyakori portszámok:**

| Port  | Tipikus felhasználás    |
| ----- | ----------------------- |
| 80    | HTTP                    |
| 443   | HTTPS                   |
| 3000  | Fejlesztői webszerverek |
| 3600  | Saját Node.js szerver   |
| 3306  | MySQL                   |
| 27017 | MongoDB                 |

Például a `http://localhost:3600` cím azt jelenti, hogy a saját számítógépünkön futó szervert a 3600-as porton érjük el.
