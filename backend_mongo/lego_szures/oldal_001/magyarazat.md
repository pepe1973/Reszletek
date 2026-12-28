### **A kód magyarázata**

```javascript
app.get('/api/frontend-lego-szures/:ar', async (req, res) => {});
```

- Az `app.get()` egy GET típusú HTTP-kérés kezelésére szolgáló Express metódus.
- A `'/api/frontend-lego-szures/:ar'` az API végpontja, amelyen keresztül a frontend ár alapján kérheti le a LEGO figurákat.
- A `:ar` egy dinamikus útvonalparaméter, amely az URL-ben kapott árat jelöli.
- Az `async` jelzi, hogy a függvény aszinkron műveleteket is végrehajthat.
- A `req` (request) objektum tartalmazza a kliens kérésének adatait.
- A `res` (response) objektum segítségével a szerver választ küldhet a kliensnek.

**Példa URL:**

```plaintext
http://localhost:3600/api/frontend-lego-szures/10000
```

Ebben az esetben a `:ar` paraméter értéke `10000`, amely a `req.params.ar` segítségével érhető el.
