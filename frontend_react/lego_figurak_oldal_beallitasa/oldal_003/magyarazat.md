### **A kód magyarázata**

```jsx
const LegoFigures = () => {
    return <div className="lego-figures-kontener"></div>;
};
```

- A `LegoFigures` egy React függvénykomponens, amely a LEGO figurák oldalának megjelenítéséért felelős.
- A `=>` a nyílfüggvény (arrow function) szintaxisa.
- A `return` visszaadja a komponens által megjelenítendő JSX-elemet.
- A `div` egy HTML-elemet jelöl, amely a `lego-figures-kontener` CSS-osztályt kapja.
- A komponens jelenleg egy üres `div` elemet jelenít meg.

### **Függvénykomponensek Reactben**

A függvénykomponens egy JavaScript-függvény, amely JSX-et ad vissza. Segítségével a felhasználói felület különálló, újrafelhasználható részekre bontható.

- A komponensek neve nagybetűvel kezdődik, például `LegoFigures`.
- Más komponensekben JSX-elemként használhatók: `<LegoFigures />`.
- Paraméterként `props` értékeket fogadhatnak.
- Hookok segítségével állapotot kezelhetnek (`useState`), illetve mellékhatásokat kezelhetnek (`useEffect`).

A függvénykomponensek a React alkalmazások egyik alapvető építőelemei.
