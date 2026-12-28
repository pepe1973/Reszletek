### **A kód magyarázata**

```jsx
<input
    type="number"
    id="nagyobb"
    onChange={(e) => setAr(e.target.value)}
/>
<button onClick={szures}>Drágább figurák</button>
```

- Az `<input>` egy számok bevitelére alkalmas mezőt hoz létre (`type="number"`).
- Az `id="nagyobb"` egyedi azonosítót rendel a mezőhöz.
- Az `onChange` esemény akkor fut le, amikor a felhasználó módosítja a mező értékét.
- Az `e.target.value` kiolvassa a beírt értéket.
- A `setAr()` eltárolja a beírt értéket a React állapotában.
- A gombra kattintva az `onClick` meghívja a `szures()` függvényt, amely elvégzi a figurák ár szerinti szűrését.
