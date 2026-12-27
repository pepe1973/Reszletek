### **A kód magyarázata**

```js
app.post('/api/new-figure', async (req, res) => {});
```

Az `app.post()` segítségével létrehozunk egy POST típusú végpontot (endpointot), amely a `/api/new-figure` útvonalon fogadja a HTTP-kéréseket.

A második paraméter egy aszinkron callback függvény, amely a beérkező kérés (`req`) és a szerver válaszának (`res`) kezeléséért felelős.

- `app.post()` – POST típusú végpont létrehozása.
- `'/api/new-figure'` – a végpont elérési útvonala.
- `async` – lehetővé teszi az aszinkron műveletek, például az adatbázis-műveletek `await` használatát.
- `req` – a beérkező kérés adatait tartalmazza.
- `res` – a szerver válaszának elküldésére szolgál.

### **A POST HTTP-metódus magyarázata**

A POST egy HTTP-metódus, amelyet elsősorban új adatok szerverre történő küldésére és létrehozására használunk.

Például egy új LEGO-figura adatait küldhetjük el a szervernek JSON formátumban.

A küldött adatok a kérés törzsében (`request body`) találhatók, amelyeket Express.js-ben a `req.body` segítségével érhetünk el.

**Jellemző felhasználási területei:**

- Új rekord létrehozása az adatbázisban.
- Űrlapadatok elküldése.
- Regisztráció és bejelentkezés.
- Fájlok feltöltése.

![kep_002.png](../kepek/kep_002.png)
