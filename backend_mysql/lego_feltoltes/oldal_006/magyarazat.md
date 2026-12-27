### **A kód magyarázata**

```js
return res.status(201).json({ msg: 'Sikeres feltöltés!' });
```

A szerver sikeres adatmentés esetén HTTP 201-es státuszkóddal JSON formátumú választ küld vissza a kliensnek.

- `return` – visszaküldi a választ, és lezárja az aktuális függvény végrehajtását.
- `res.status(201)` – beállítja a HTTP 201-es státuszkódot.
- `.json()` – JSON formátumú választ küld a kliensnek.
- `msg` – a válaszban található üzenet, amely jelzi a sikeres feltöltést.

### **A HTTP-státuszkódok magyarázata**

A HTTP-státuszkódok háromjegyű számok, amelyek a szerver válaszának eredményéről tájékoztatják a klienst.

A státuszkódok öt fő csoportba sorolhatók:

| Kód | Jelentés           | Példa                              |
| --- | ------------------ | ---------------------------------- |
| 1xx | Információs válasz | 100 – Continue                     |
| 2xx | Sikeres kérés      | 200 – OK, 201 – Created            |
| 3xx | Átirányítás        | 301 – Moved Permanently            |
| 4xx | Kliensoldali hiba  | 400 – Bad Request, 404 – Not Found |
| 5xx | Szerveroldali hiba | 500 – Internal Server Error        |

**Gyakran használt státuszkódok Express.js alkalmazásokban:**

- `200 OK` – a kérés sikeresen végrehajtódott.
- `201 Created` – új adat vagy erőforrás sikeresen létrejött.
- `400 Bad Request` – hibás vagy érvénytelen kérés.
- `401 Unauthorized` – a felhasználó nincs hitelesítve.
- `403 Forbidden` – a felhasználónak nincs megfelelő jogosultsága.
- `404 Not Found` – a keresett erőforrás nem található.
- `500 Internal Server Error` – váratlan szerveroldali hiba történt.

**Fontos:** Új LEGO-figura adatbázisba történő mentésekor a `201 Created` státuszkód használata megfelelő, mert új dokumentum jött létre.
