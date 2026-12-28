### **A kód magyarázata**

```jsx
const Home = () => {
    return <div className="home-kontener"></div>;
};
```

- A `Home` egy függvénykomponens, amely a főoldal megjelenítéséért felelős.
- A `()` után található `=>` az úgynevezett nyílfüggvény (arrow function) szintaxisa.
- A `return` visszaadja a komponens által megjelenítendő JSX-elemet.
- A `div` egy HTML-elemet jelöl, amely a `home-kontener` CSS-osztályt kapja.
- A komponens jelenleg egy üres `div` elemet jelenít meg.

### **Függvénykomponensek Reactben**

A függvénykomponens egy JavaScript-függvény, amely JSX-et ad vissza. A React ezek segítségével építi fel a felhasználói felületet.

- A komponensek neve nagybetűvel kezdődik, például `Home`.
- A komponensek más komponensekben is felhasználhatók.
- Paraméterként `props` értékeket fogadhatnak.
- Hookok segítségével állapotot kezelhetnek (`useState`), illetve egyéb React-funkciókat használhatnak.

**Példa a komponens felhasználására:**

```jsx
function App() {
    return (
        <div>
            <Home />
        </div>
    );
}
```

A `<Home />` JSX-szintaxis segítségével jeleníti meg a `Home` komponenst.
