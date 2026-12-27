### **A kód magyarázata**

```js
app.delete('/api/figure-delete/:id', async (req, res) => {});
```

- `app.delete()` – Express útvonalkezelő, amely DELETE típusú HTTP-kéréseket fogad.
- `'/api/figure-delete/:id'` – Az API végpontja. A `:id` egy dinamikus útvonalparaméter, amely a törlendő LEGO-figura azonosítóját jelöli. Értéke a `req.params.id` segítségével érhető el.
- `async` – Lehetővé teszi aszinkron műveletek, például adatbázis-műveletek végrehajtását az `await` használatával.
- `req` – A beérkező HTTP-kérés adatait tartalmazza.
- `res` – A szerver válaszának elküldésére szolgál.

### **A DELETE HTTP-metódus magyarázata**

A **DELETE** HTTP-metódust egy már létező erőforrás törlésére használjuk.

Ebben a projektben egy LEGO-figura adatbázisból történő törlésére szolgál.

- A törlendő rekord azonosítója az URL-ben szerepel.
- A szerver az azonosító alapján megkeresi a megfelelő dokumentumot.
- Ha megtalálja, törli az adatbázisból.
- A művelet eredményéről HTTP-státuszkóddal és szükség esetén válaszüzenettel tájékoztatja a klienst.

**Példa:**

```text
DELETE http://localhost:3600/api/figure-delete/605
```

Ez a kérés az `605` azonosítójú LEGO-figura törlését kezdeményezi.

![kep_001.png](../kepek/kep_001.png)
