### **A kód magyarázata**

```js
dbConnect()
    .then(() => {})
    .catch((error) => {
        console.error(`Kezdési hiba: ${error.message}`);
    });
```

- `dbConnect()`: meghívja az adatbázis-kapcsolatot létrehozó függvényt. A függvény egy Promise objektumot ad vissza.
- `.then(() => {})`: akkor fut le, ha az adatbázis-kapcsolat létrehozása sikeres.
- `.catch((error) => {})`: akkor fut le, ha a kapcsolat létrehozása során hiba történik.
- `console.error()`: kiírja a hibaüzenetet a konzolra.
- `error.message`: tartalmazza a hiba szöveges leírását.

### **A Promise-ok then és catch ágai**

A **Promise** egy JavaScript-objektum, amely egy aszinkron művelet később rendelkezésre álló eredményét vagy hibáját képviseli.

A Promise három állapotú lehet:

- `pending`: a művelet még folyamatban van.
- `fulfilled`: a művelet sikeresen befejeződött.
- `rejected`: a művelet hibával fejeződött be.

**A két legfontosabb metódus:**

- `.then()`: a Promise sikeres teljesülésekor hajtódik végre. Itt dolgozhatjuk fel a művelet eredményét.
- `.catch()`: a Promise elutasításakor hajtódik végre. Itt kezelhetjük a bekövetkezett hibát.

**Egyszerű példa:**

```js
adatLekerdezes()
    .then((eredmeny) => {
        console.log(eredmeny);
    })
    .catch((hiba) => {
        console.error(hiba.message);
    });
```

A `.then()` és a `.catch()` egymás után láncolható, így elkülöníthetjük a sikeres működés és a hibakezelés feladatait.
