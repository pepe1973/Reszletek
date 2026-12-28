### **A kód magyarázata**

```javascript
return res.status(200).json({ legoFigurak: legoFigurak[0] });
```

- A `res.status(200)` beállítja a HTTP-válasz státuszkódját. A 200-as kód sikeres kérést jelent.
- A `.json()` JSON formátumban küldi vissza az adatokat a frontendnek.
- A `{ legoFigurak: legoFigurak[0] }` egy objektumot hoz létre, amelynek `legoFigurak` nevű tulajdonsága a `legoFigurak` tömb első elemét tartalmazza.
- A `legoFigurak[0]` a `pool.query()` által visszaadott tömb első eleme, vagyis az adatbázis-lekérdezés eredményét tartalmazó rekordtömb.
- A `return` lezárja a függvény végrehajtását a válasz elküldése után.

**A működés lényege:** A backend a MySQL-adatbázisból lekért LEGO figurák listáját JSON formátumban visszaküldi a React frontend számára.
