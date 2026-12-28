### **A kód magyarázata**

```jsx
<div className="szurok-kontener">
    <div className="gombok-kontener">
        {penznem === 'forint' ? (
            <button onClick={() => atvalt('forint')}>Ár euróban</button>
        ) : (
            <button onClick={() => atvalt('euro')}>Ár forintban</button>
        )}
    </div>
</div>
```

- A `szurok-kontener` osztályú `div` a szűrőelemeket tartalmazó külső konténer.
- A `gombok-kontener` osztályú belső `div` a gombok elhelyezéséért felelős.
- A `penznem === 'forint'` feltétel ellenőrzi az aktuális pénznemet.
- Ha a pénznem forint, az „Ár euróban” gomb jelenik meg.
- Ha a pénznem nem forint, az „Ár forintban” gomb jelenik meg.
- Az `onClick` eseménykezelő a gomb megnyomásakor meghívja az `atvalt()` függvényt.
- Az `atvalt('forint')` vagy `atvalt('euro')` átadja a függvénynek a kiválasztott pénznemet.

**A működés lényege:** A felületen mindig az aktuális pénznemhez képest ellentétes pénznemre történő váltást kínáló gomb jelenik meg.
