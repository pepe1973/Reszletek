### **A kód magyarázata**

```jsx
<button onClick={() => nyelvValt('magyar')}>Angol</button>
```

- A `<button>` egy kattintható HTML-gombot hoz létre.
- Az `onClick` eseménykezelő a gomb megnyomásakor hajtódik végre.
- A `() =>` egy nyílfüggvény, amely kattintáskor meghívja a `nyelvValt()` függvényt.
- A `'magyar'` paraméterként kerül átadásra a függvénynek.
- A gombon az „Angol” felirat jelenik meg.

**A működés lényege:** A gomb megnyomásakor meghívódik a `nyelvValt('magyar')` függvény. A tényleges nyelvváltás a `nyelvValt()` függvény működésétől függ.
