### **A kód magyarázata**

```js
app.put('/api/figure-update/:id', async (req, res) => {});
```

- `app.put()` – Express útvonalkezelő, amely PUT típusú HTTP-kéréseket fogad.
- `'/api/figure-update/:id'` – Az API végpontja. A `:id` egy dinamikus útvonalparaméter, amely a módosítandó LEGO-figura azonosítóját jelöli. Értéke a `req.params.id` segítségével érhető el.
- `async` – Lehetővé teszi az aszinkron műveletek, például az adatbázis-módosítások `await` használatát.
- `req` – A beérkező HTTP-kérés adatait tartalmazza.
- `res` – A szerver válaszának elküldésére szolgál.

### **A PUT HTTP-metódus magyarázata**

A **PUT** HTTP-metódust egy már létező erőforrás módosítására használjuk. Ebben a projektben egy meglévő LEGO-figura adatainak frissítésére szolgál.

- A módosítandó rekord azonosítója az URL-ben szerepel.
- A módosított adatokat általában a kérés törzsében (`req.body`) küldjük el.
- A szerver az azonosító alapján megkeresi a megfelelő dokumentumot, majd frissíti annak adatait.

**Példa:** a `PUT /api/figure-update/123` kérés a `123` azonosítójú LEGO-figura módosítását kezdeményezi.

![kep_001.png](../kepek/kep_001.png)
