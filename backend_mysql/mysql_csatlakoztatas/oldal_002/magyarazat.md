### **A kód magyarázata**

```javascript
const pool = mysql.createPool({
    host: process.env.MYSQL_HOST,
    user: process.env.MYSQL_USER,
    password: process.env.MYSQL_PASSWORD,
    database: process.env.MYSQL_DATABASE,
});
```

A `mysql.createPool()` függvény létrehoz egy **adatbázis-kapcsolatpoolt** (kapcsolatkészletet), amelyen keresztül a Node.js alkalmazás kommunikálhat a MySQL-adatbázissal.

A kapcsolat beállításait a `.env` fájlban tárolt környezeti változókból olvassuk be.

- **host:** A MySQL-szerver címe.
- **user:** Az adatbázis felhasználóneve.
- **password:** Az adatbázis felhasználójának jelszava.
- **database:** A használni kívánt adatbázis neve.
- **pool:** A létrehozott kapcsolatpoolt tároló változó.

### **A createPool() függvény magyarázata**

A `createPool()` a `mysql2` csomag egyik fontos függvénye. Segítségével több adatbázis-kapcsolatot kezelhetünk egy közös kapcsolatkészletben.

**Előnyei:**

- Nem szükséges minden lekérdezéshez új adatbázis-kapcsolatot létrehozni.
- A kapcsolatok újra felhasználhatók.
- Hatékonyabbá teszi a párhuzamos adatbázis-műveleteket.
- A kapcsolatokat automatikusan kezeli a pool.

A kapcsolatpool használatával az alkalmazás hatékonyabban kommunikálhat a MySQL-adatbázissal.
