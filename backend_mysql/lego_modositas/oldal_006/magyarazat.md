### **A kód magyarázata**

```js
return res.status(200).json({ msg: 'Sikeres módosítás!' });
```

- `res.status(200)` – Beállítja a HTTP 200 OK státuszkódot, amely sikeres módosítást jelez.
- `.json()` – JSON formátumú választ küldene a kliensnek.
- `return` – Lezárja az útvonalkezelő további végrehajtását.

### **A 200 és 204 státuszkód használata PUT esetén**

Mindkét státuszkód sikeres módosítást jelez, de a válasz tartalmában különböznek.

\- **200 OK:** A módosítás sikeres, és a szerver választartalmat is küldhet, például JSON-üzenetet.

```js
return res.status(200).json({ msg: 'Sikeres módosítás!' });
```

\- **204 No Content:** A módosítás sikeres, de a szerver nem küld vissza választörzset.

```js
return res.status(204).end();
```

**Összefoglalva:**

- `200` – Sikeres módosítás, JSON-válasszal.
- `204` – Sikeres módosítás, válasz törzse nélkül.

A projektben, ha szeretnénk visszaküldeni a „Sikeres módosítás!” üzenetet, a **200 OK** használata a megfelelő választás.
