### **A kód magyarázata**

```javascript
const pool = require('./utils/dbConnection.js');
const PORT = process.env.PORT || 3600;
```

- **Első sor:** A `require()` segítségével betöltjük a `dbConnection.js` fájlból exportált MySQL-kapcsolatpoolt. A `pool` változón keresztül tudjuk majd elérni az adatbázist.
- **Második sor:** A `PORT` változóban eltároljuk a szerver portszámát. Elsőként a `.env` fájlban megadott `PORT` környezeti változó értékét használjuk. Ha ez nem áll rendelkezésre, akkor a `3600` érték lesz az alapértelmezett.

A `||` (logikai VAGY) operátor a bal oldali értéket használja, ha az igaznak tekinthető (truthy), ellenkező esetben a jobb oldali értéket adja vissza.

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
