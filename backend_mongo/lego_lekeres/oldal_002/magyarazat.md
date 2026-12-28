### **A kód magyarázata**

```javascript
app.get('/api/frontend-lego-leker', async (req, res) => {});
```

- Az `app.get()` egy GET típusú HTTP-kérés kezelésére szolgáló Express metódus.
- A `'/api/frontend-lego-leker'` az API végpontja, amelyen keresztül a frontend lekérheti a LEGO figurák adatait.
- Az `async` jelzi, hogy a visszahívási függvény aszinkron műveleteket is végrehajthat.
- A `req` (request) objektum a kliens kérésének adatait tartalmazza.
- A `res` (response) objektum segítségével a szerver választ küldhet a kliensnek.

### **A GET HTTP metódus**

A GET egy HTTP-metódus, amelynek feladata az adatok lekérése a szerverről.

- Segítségével adatokat kérhetünk le az adatbázisból.
- A GET kérés alapvetően nem módosítja az adatbázis tartalmát.
- A szerver a lekért adatokat HTTP-válaszban küldi vissza.
- Expressben az `app.get()` metódussal definiálhatunk GET végpontokat.

**Példa:** A LEGO figurák oldal betöltésekor a React frontend GET kérést küld a `/api/frontend-lego-leker` végpontra, ahonnan megkapja a megjelenítéshez szükséges adatokat.
