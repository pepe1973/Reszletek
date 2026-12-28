### **A kód magyarázata**

```javascript
const legoFigurak = await pool.query('SELECT * FROM legofigurak');
```

- A `pool.query()` SQL-lekérdezést hajt végre a MySQL-adatbázison.
- A `SELECT * FROM legofigurak` lekérdezi a `legofigurak` tábla összes rekordját és oszlopát.
- Az `await` megvárja az adatbázis-lekérdezés befejezését.
- A `legoFigurak` változó eltárolja a lekérdezés eredményét.

### **Milyen típusú adat a legoFigurak?**

A `mysql2` csomag Promise-alapú `pool.query()` metódusa két elemből álló tömböt ad vissza:

1. Az első elem a lekérdezés eredménye, amely egy objektumokat tartalmazó tömb (RowDataPacket[]).
2. A második elem a lekérdezés metaadatait tartalmazza.

**Fontos:** A jelenlegi kódban a `legoFigurak` egy kételemű tömb, nem közvetlenül a rekordokat tartalmazó tömb.

Ha csak a rekordokat szeretnénk eltárolni, használhatunk tömbdestrukturálást:

```javascript
const [legoFigurak] = await pool.query('SELECT * FROM legofigurak');
```

Ebben az esetben a `legoFigurak` egy objektumokat tartalmazó tömb lesz, amelyben minden objektum egy-egy adatbázisrekordot képvisel.
