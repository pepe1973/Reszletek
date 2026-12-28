### **A kód magyarázata**

```jsx
const [ar, setAr] = useState(0);

async function szures() {
    try {
        const response = await fetch(`http://localhost:3600/api/frontend-lego-szures/${ar}`);

        const valasz = await response.json();

        if (response.ok) {
            const legoFigurak = valasz.legoFigurak;
            setLegoFigures(legoFigurak);
        } else {
            throw new Error(valasz.msg);
        }
    } catch (error) {
        console.error(`Adatlekérés hiba: ${error.message}`);
    }
}
```

- A `useState(0)` létrehozza az `ar` állapotváltozót, amely kezdetben 0 értékű.
- A `setAr()` segítségével módosítható a megadott ár.
- A `szures()` aszinkron függvény HTTP GET kérést küld a backendnek a megadott ár alapján.
- A `fetch()` az API végpontját hívja meg, az `ar` értékét útvonalparaméterként továbbítva.
- A `response.json()` feldolgozza a szervertől kapott JSON-választ.
- A `response.ok` ellenőrzi, hogy sikeres volt-e a HTTP-kérés.
- Siker esetén a `valasz.legoFigurak` kiolvassa a szűrt figurák listáját, a `setLegoFigures()` pedig frissíti a React állapotát.
- Hiba esetén a `throw new Error()` hibát dob, amelyet a `catch` ág kezel, és a konzolra írja a hibaüzenetet.
