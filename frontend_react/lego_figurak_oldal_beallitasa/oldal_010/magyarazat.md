### **A kód magyarázata**

```jsx
{
    nyelv === 'magyar' ? (
        <>
            <h1>Lego Figurák</h1>
        </>
    ) : (
        <>
            <h1>Lego Figures</h1>
        </>
    );
}
```

- A `{}` lehetővé teszi JavaScript-kifejezések használatát JSX-en belül.
- A `nyelv === 'magyar'` ellenőrzi, hogy a `nyelv` változó értéke megegyezik-e a `'magyar'` szöveggel.
- A `?` utáni rész akkor hajtódik végre, ha a feltétel igaz (`true`).
- A `:` utáni rész akkor jelenik meg, ha a feltétel hamis (`false`).
- A `<>...</>` egy React Fragment, amely lehetővé teszi több JSX-elem csoportosítását anélkül, hogy új HTML-elemet hozna létre.

**A működés lényege:** Ha a `nyelv` értéke `'magyar'`, akkor a „Lego Figurák” címsor jelenik meg, egyébként a „Lego Figures”.

### **A ternáris operátor**

A ternáris operátor egy rövid, háromoperandusú feltételes kifejezés JavaScriptben. Segítségével egyszerű `if...else` szerkezeteket írhatunk le tömörebb formában.

**Általános felépítése:**

```javascript
feltétel ? érték_ha_igaz : érték_ha_hamis;
```

- **Feltétel:** egy logikai értéket eredményező kifejezés.
- `?`**:** elválasztja a feltételt az igaz esethez tartozó értéktől.
- `:`**:** elválasztja az igaz és a hamis esethez tartozó értéket.

A ternáris operátor különösen hasznos Reactben, amikor egy feltétel alapján különböző szövegeket vagy JSX-elemeket szeretnénk megjeleníteni.
