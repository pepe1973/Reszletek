### **A kód magyarázata**

```javascript
const cors = require('cors');
app.use(cors());
```

- A `require('cors')` betölti a `cors` nevű npm csomagot.
- Az `app.use(cors())` regisztrálja a CORS middleware-t az Express alkalmazásban.
- Ennek segítségével a React frontend hozzáférhet a másik porton futó Express backend API-végpontjaihoz.

### **A cors() függvény**

A `cors()` függvény a CORS npm csomag része. Egy Express middleware-t hoz létre, amely megfelelő HTTP-válaszfejléceket állít be a böngészők közötti eredetű kérések kezeléséhez.

- A CORS jelentése: _Cross-Origin Resource Sharing_.
- Lehetővé teszi, hogy egy webalkalmazás egy másik eredetű szervertől kérjen adatokat.
- A `cors()` alapértelmezés szerint minden eredet számára engedélyezi a hozzáférést.
- Beállításokkal korlátozható, hogy mely frontend címekről érkezhetnek engedélyezett kérések.

**Példa:**

- React frontend: `http://localhost:5173`
- Express backend: `http://localhost:3600`

A két alkalmazás eltérő porton fut, ezért különböző eredetűnek számítanak. A CORS middleware lehetővé teszi közöttük a böngészőn keresztüli kommunikációt.
