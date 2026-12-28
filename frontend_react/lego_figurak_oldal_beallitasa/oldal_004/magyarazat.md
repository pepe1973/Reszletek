### **A kód magyarázata**

```jsx
const [legoFigures, setLegoFigures] = useState([]);
```

- A `useState` hook segítségével létrehozunk egy állapotváltozót a LEGO figurák tárolására.
- A `legoFigures` tartalmazza a LEGO figurák aktuális listáját.
- A `setLegoFigures` függvénnyel módosíthatjuk az állapotváltozó értékét.
- A `useState([])` egy üres tömbbel inicializálja az állapotot, mivel kezdetben még nem rendelkezünk betöltött figurákkal.
- Ha a `setLegoFigures` segítségével megváltoztatjuk az értéket, a React újrarendereli a komponenst, így a felületen is megjelenhetnek a friss adatok.
