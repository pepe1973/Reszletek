### **A kód magyarázata**

```javascript
await pool.query(
    'UPDATE legofigurak SET magyarNev = ?, angolNev = ?, ar = ?, magyarMegjegyzes = ?, angolMegjegyzes, penznem = ?, kep = ? WHERE legoId = ?',
    [magyarNev, angolNev, Number(ar), magyarMegjegyzes, angolMegjegyzes, penznem, kep, id],
);
```

A kód egy meglévő LEGO-figura adatait módosítja a MySQL-adatbázis `legofigurak` táblájában.

- **UPDATE legofigurak:** A tábla egyik vagy több rekordjának módosítására szolgál.
- **SET:** Meghatározza, hogy mely oszlopok értékeit szeretnénk megváltoztatni.
- **?:** Helyettesítő paraméterek, amelyek helyére az átadott tömb megfelelő értékei kerülnek.
- **Number(ar):** Az ár értékét számmá alakítja.
- **WHERE legoId = ?:** Meghatározza, hogy melyik LEGO-figurát szeretnénk módosítani. Az `id` változó tartalmazza a keresett figura azonosítóját.
- **await:** Megvárja az adatbázis-művelet befejezését.

A `WHERE` feltétel különösen fontos: nélküle a tábla összes rekordja módosulna.
