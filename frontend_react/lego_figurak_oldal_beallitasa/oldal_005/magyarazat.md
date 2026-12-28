### **A kód magyarázata**

```jsx
useEffect(() => {
    const adatlekerAdatbazisbol = async () => {};

    adatlekerAdatbazisbol();
}, []);
```

- A `useEffect` hook segítségével mellékhatást hajtunk végre a komponens betöltődésekor.
- Az `adatlekerAdatbazisbol` egy aszinkron függvény, amely az adatbázisból történő adatlekérés feladatát végzi majd.
- Az `async` kulcsszó jelzi, hogy a függvény aszinkron műveleteket is végrehajthat, például `await` segítségével adatokat kérhet le.
- Az `adatlekerAdatbazisbol()` meghívja a létrehozott függvényt.
- A `useEffect` második paramétere az üres függőségi tömb (`[]`). Ez azt jelenti, hogy az effektus a komponens első betöltődésekor fut le.

**Fontos:** Az `async` függvényt a `useEffect` belsejében hozzuk létre és hívjuk meg, mert maga a `useEffect` visszahívási függvénye nem lehet közvetlenül `async`.
