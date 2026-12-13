### **A kód magyarázata**

```js
return res.status(200).json({ msg: 'Sikeres törlés!' });
```

- `res.status(200)` – Beállítja a HTTP 200 OK státuszkódot, amely sikeres törlést jelez.
- `.json()` – JSON formátumú választ küldene a kliensnek.
- `return` – Lezárja az útvonalkezelő további végrehajtását.

### **A 200 és 204 státuszkód használata DELETE esetén**

Mindkét státuszkód sikeres törlést jelez, de a válasz tartalmában különböznek.

\- **200 OK:** A törlés sikeres, és a szerver választartalmat is küldhet, például JSON-üzenetet.

```js
return res.status(200).json({ msg: 'Sikeres törlés!' });
```

\- **204 No Content:** A törlés sikeres, de a szerver nem küld vissza választörzset.

```js
return res.status(204).end();
```

**Összefoglalva:**

- `200` – Sikeres törlés, JSON-válasszal.
- `204` – Sikeres törlés, válasz törzse nélkül.

A projektben, ha szeretnénk visszaküldeni a „Sikeres törlés!” üzenetet, a **200 OK** használata a megfelelő választás.
