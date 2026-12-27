### **A kód magyarázata**

```javascript
const pool = mysql
    .createPool({
        host: process.env.MYSQL_HOST,
        user: process.env.MYSQL_USER,
        password: process.env.MYSQL_PASSWORD,
        database: process.env.MYSQL_DATABASE,
    })
    .promise();
```

A kód létrehoz egy MySQL-adatbázis kapcsolatpoolt a `createPool()` függvény segítségével, majd a `.promise()` metódussal Promise-alapú működésre állítja át.

A kapcsolódáshoz szükséges adatokat a `.env` fájlban tárolt környezeti változókból olvassa be.

### **A .promise() metódus magyarázata**

A `.promise()` metódus a `mysql2` csomagban lehetővé teszi, hogy az adatbázis-műveleteket Promise-alapú módon hajtsuk végre.

Ennek köszönhetően használhatjuk az `async/await` szintaxist, amely egyszerűbbé és átláthatóbbá teszi az aszinkron adatbázis-műveletek kezelését.

**Példa:**

```javascript
const [eredmeny] = await pool.query('SELECT * FROM tipus');
```

Az `await` megvárja az SQL-lekérdezés eredményét, a `pool.query()` pedig Promise-t ad vissza. A destrukturálás segítségével az eredmény első elemét az `eredmeny` változóba helyezzük.
