### **A kód magyarázata**

```jsx
if (response.ok) {
    const legoFigurak = valasz.legoFigurak;
    setLegoFigures(legoFigurak);
} else {
    throw new Error(valasz.msg);
}
```

- A `response.ok` ellenőrzi, hogy a HTTP-válasz sikeres-e. Értéke `true`, ha a státuszkód 200–299 közé esik.
- Ha a válasz sikeres, a `valasz.legoFigurak` kiolvassa a szervertől kapott objektum `legoFigurak` tulajdonságát.
- A `const legoFigurak` változó eltárolja a kapott LEGO figurák listáját.
- A `setLegoFigures(legoFigurak)` frissíti a React állapotváltozóját, így a komponens újrarenderelődik, és megjelenítheti az új adatokat.
- Ha a válasz nem sikeres, a `throw new Error(valasz.msg)` hibaobjektumot hoz létre a szervertől kapott hibaüzenettel.
- A keletkező hibát a környező `try...catch` szerkezet kezelheti.

**A működés lényege:** Sikeres adatlekérés esetén a frontend eltárolja a kapott LEGO figurákat a React állapotváltozójában, hiba esetén pedig kivételt dob.
