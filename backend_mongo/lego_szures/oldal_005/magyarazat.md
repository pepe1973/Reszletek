### **A kód magyarázata**

```javascript
return res.status(200).json({ legoFigurak });
```

- A `res` (response) objektum segítségével a backend HTTP-választ küld a frontendnek.
- A `.status(200)` beállítja a HTTP-státuszkódot. A 200-as kód sikeres kérést jelent.
- A `.json()` JSON formátumban küldi vissza az adatokat.
- A `{ legoFigurak }` egy objektum, amely a `legoFigurak` változó értékét tartalmazza.
- A `return` lezárja a függvény végrehajtását a válasz elküldése után.

**A működés lényege:** A backend sikeres adatlekérés esetén visszaküldi a LEGO figurák listáját a React frontend számára.
