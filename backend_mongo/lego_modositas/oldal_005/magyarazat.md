### **A kód magyarázata**

```js
await LegoFigureModel.findByIdAndUpdate(
    { _id: id },
    {
        $set: {
            magyarNev,
            angolNev,
            ar,
            magyarMegjegyzes,
            angolMegjegyzes,
            penznem,
            kep,
        },
    },
);
```

- `await` – Megvárja az adatbázis-művelet befejeződését.
- `LegoFigureModel.findByIdAndUpdate()` – Megkeresi a módosítandó LEGO-figurát az azonosítója alapján, majd frissíti az adatait.
- `{ _id: id }` – Megadja a módosítandó dokumentum azonosítóját.
- `$set` – Beállítja a felsorolt mezők új értékeit.
- `magyarNev`**,&#x20;**`angolNev`**,&#x20;**`ar`**&#x20;stb.** – A frissítéshez szükséges új adatokat tartalmazzák.

### **A $set operátor magyarázata**

A `$set` a MongoDB frissítőoperátora, amely egy dokumentum megadott mezőinek értékét módosítja.

- Ha a mező már létezik, frissíti annak értékét.
- Ha a mező még nem létezik, létrehozza azt.
- A dokumentum többi, nem érintett mezőjét változatlanul hagyja.

**Példa:**

```js
{
    $set: {
        magyarNev: "Newt Scamander",
        ar: 7990
    }
}
```

Ez a művelet a `magyarNev` és az `ar` mezőket módosítja, a dokumentum többi adatát pedig érintetlenül hagyja.
