### **A kód magyarázata**

```javascript
const legoFigurak = await pool.query('SELECT * FROM legofigurak WHERE ar >= ?', [Number(ar)]);
```

- A `pool.query()` SQL-lekérdezést hajt végre a MySQL-adatbázison.
- A `SELECT *` lekérdezi a `legofigurak` tábla összes oszlopát.
- A `WHERE ar >= ?` feltétel csak azokat a rekordokat választja ki, amelyeknél az ár nagyobb vagy egyenlő a megadott értéknél.
- A `?` egy paraméterhelyettesítő, amelynek értékét a második paraméterként megadott tömb biztosítja.
- A `Number(ar)` számmá alakítja az `ar` változó értékét.
- Az `await` megvárja az adatbázis-lekérdezés befejezését.

### **Milyen típusú adat a legoFigurak?**

A `mysql2` Promise-alapú `pool.query()` metódusa egy kételemű tömböt ad vissza:

1. Az első elem egy `RowDataPacket` objektumokat tartalmazó tömb, amely a lekérdezés eredményeit tárolja.
2. A második elem a lekérdezés metaadatait tartalmazza.

Ezért a `legoFigurak` jelenleg egy **kételemű tömb**, amelynek első eleme tartalmazza a lekérdezett LEGO figurák listáját.

Ha közvetlenül a rekordokat tartalmazó tömböt szeretnénk megkapni, használhatunk tömbdestrukturálást:

```javascript
const [legoFigurak] = await pool.query('SELECT * FROM legofigurak WHERE ar >= ?', [Number(ar)]);
```

Ebben az esetben a `legoFigurak` egy `RowDataPacket[]` típusú tömb lesz. Minden eleme egy-egy adatbázisrekordot képviselő objektum.
