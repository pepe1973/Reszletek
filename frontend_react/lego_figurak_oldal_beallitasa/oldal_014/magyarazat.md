### **A kód magyarázata**

```jsx
const [nyelv, setNyelv] = useState('magyar');

function nyelvValt(ny) {
    if (ny === 'magyar') {
        setNyelv('angol');
    } else {
        setNyelv('magyar');
    }
}
```

- A `useState('magyar')` létrehoz egy React-állapotot, amelynek kezdeti értéke `'magyar'`.
- A `nyelv` változó tárolja az aktuálisan kiválasztott nyelvet.
- A `setNyelv()` függvény segítségével módosítható a nyelv állapota.
- A `nyelvValt()` függvény a `ny` paraméter alapján váltja a nyelvet.
- Ha a paraméter értéke `'magyar'`, akkor az állapot `'angol'` lesz.
- Minden más esetben az állapot `'magyar'` értéket kap.
- Az állapot megváltozásakor a React újrarendereli a komponenst, így a felületen megjelenhet a kiválasztott nyelvhez tartozó tartalom.
