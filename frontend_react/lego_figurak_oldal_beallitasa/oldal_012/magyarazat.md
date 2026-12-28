### **A kód magyarázata**

```jsx
const [penznem, setPenznem] = useState('forint');

function atvalt(pn) {
    if (pn === 'forint') {
        setPenznem('euro');
    } else {
        setPenznem('forint');
    }
}
```

- A `useState('forint')` létrehoz egy állapotváltozót, amelynek kezdeti értéke `'forint'`.
- A `penznem` tárolja az aktuálisan kiválasztott pénznemet.
- A `setPenznem` segítségével módosíthatjuk a pénznem értékét.
- Az `atvalt()` függvény a pénznemváltásért felelős.
- A `pn` paraméterként kapja meg az aktuális pénznem értékét.
- Az `if` feltétel ellenőrzi, hogy a kapott érték `'forint'`-e.
- Ha igen, a `setPenznem('euro')` euróra állítja a pénznemet.
- Ellenkező esetben a `setPenznem('forint')` forintra vált.

**A működés lényege:** A függvény felváltva módosítja a pénznem állapotát forintról euróra, illetve euróról forintra. A React az állapotváltozás után újrarendereli a komponenst.
