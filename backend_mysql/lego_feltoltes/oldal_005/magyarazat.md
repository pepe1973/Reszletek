### **A kód magyarázata**

```javascript
await pool.query(
    'INSERT INTO legofigurak (magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem ,kep) VALUES (?, ?, ?, ?, ?, ?, ?)',
    [magyarNev, angolNev, Number(ar), magyarMegjegyzes, angolMegjegyzes, penznem, kep],
);
```

A kód egy új LEGO-figura adatait szúrja be a MySQL-adatbázis `legofigurak` táblájába.

- **INSERT INTO legofigurak:** Új rekordot hoz létre a `legofigurak` táblában.
- **Oszlopnevek:** Meghatározzák, hogy mely mezőkbe kerüljenek az adatok.
- **VALUES (?, ?, ?, ?, ?, ?):** A kérdőjelek az átadott értékek helyét jelölik.
- **Number(ar):** Az ár értékét számmá alakítja.
- **await:** Megvárja az adatbázis-művelet befejezését.

### **A pool.query() függvény magyarázata**

A `pool.query()` a `mysql2` csomag egyik metódusa, amellyel SQL-lekérdezéseket hajthatunk végre a MySQL-adatbázison.

A metódus első paramétere az SQL-utasítás, a második pedig az átadandó értékek tömbje.

**A kérdőjelek (**`?`**) szerepe:**

A kérdőjelek helyettesítő paraméterek (placeholderek). A `mysql2` a tömbben megadott értékeket a megfelelő helyekre illeszti be.

Ez biztonságosabbá teszi a lekérdezést, mert segít megelőzni az SQL-injection támadásokat.

Mivel korábban a `.promise()` metódussal Promise-alapúvá tettük a kapcsolatpoolt, az `await` segítségével megvárhatjuk a lekérdezés eredményét.
