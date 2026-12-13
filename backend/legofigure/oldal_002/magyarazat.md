### **A kód magyarázata**

```js
const legoFigureScheme = new mongoose.Schema();
```

- `mongoose.Schema()`: létrehoz egy új Mongoose sémát.
- `legoFigureScheme`: ebben a változóban tároljuk a létrehozott sémát.
- A séma segítségével meghatározhatjuk, hogy a MongoDB-ben tárolt LEGO-figurák dokumentumai milyen mezőket és adattípusokat tartalmazzanak.

### **A Mongoose sémák**

A **Mongoose Schema** egy olyan leírás, amely meghatározza a MongoDB-gyűjteményben tárolt dokumentumok szerkezetét.

A sémában megadhatjuk:

- A mezők nevét.
- A mezők adattípusát (`String`, `Number`, `Boolean`, `Date` stb.).
- A mezők kötelezőségét (`required`).
- Az alapértelmezett értékeket (`default`).
- Az egyéb ellenőrzési szabályokat (validációkat).

**Példa egy LEGO-figura sémára:**

```js
const legoFigureScheme = new mongoose.Schema({
    magyarNev: String,
    angolNev: String,
    ar: Number,
    penznem: String,
    kep: String,
});
```

Ebben a példában meghatároztuk, hogy egy LEGO-figura dokumentuma milyen mezőket tartalmazhat, és azok milyen típusú adatokat tárolhatnak.

**Fontos:** A séma önmagában még nem hoz létre adatbázis-gyűjteményt. A sémából létrehozott Mongoose modell segítségével végezhetünk adatbázis-műveleteket.
