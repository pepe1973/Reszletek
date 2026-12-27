### **A kód magyarázata**

```js
app.use(express.json());
```

Az `express.json()` middleware feldolgozza a beérkező HTTP-kérések JSON formátumú törzsét (request body), és az adatokat elérhetővé teszi az `app` alkalmazásban a `req.body` objektumon keresztül.

### **A body-parser magyarázata**

A `body-parser` egy Express.js middleware, amely a HTTP-kérések törzsében érkező adatok feldolgozására szolgál.

Segítségével különböző formátumú adatokat, például JSON- vagy URL-kódolt adatokat tudunk feldolgozni.

**Fontos:** Az Express 4.16-os verziójától kezdve a JSON és az URL-kódolt adatok feldolgozásához szükséges funkciók már beépültek az Expressbe.

Ezért külön `body-parser` csomag telepítése helyett használhatjuk például:

- `express.json()` – JSON formátumú adatok feldolgozása.
- `express.urlencoded({ extended: true })` – URL-kódolt adatok feldolgozása.

### **A middleware-ek magyarázata**

A middleware-ek olyan köztes függvények az Express.js alkalmazásokban, amelyek a beérkező HTTP-kérések és a szerver válasza között hajtanak végre különböző műveleteket.

Feladataik lehetnek például:

- A beérkező adatok feldolgozása.
- A felhasználók azonosítása és jogosultságuk ellenőrzése.
- Hibák kezelése.
- Naplózás (logging).
- A kérések módosítása vagy továbbítása.

A middleware-ek az `app.use()` segítségével regisztrálhatók, és egymás után hajtódnak végre.

**Példa:**

```js
app.use(express.json());
```

Ez a middleware feldolgozza a JSON formátumú adatokat, és elérhetővé teszi azokat a `req.body` objektumban.

![kep_001.png](../kepek/kep_001.png)
