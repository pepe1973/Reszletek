### **A kód magyarázata**

```jsx
const Navbar = () => {
    return <div className="navbar-kontener"></div>;
};
```

A kód egy `Navbar` nevű React függvénykomponenst hoz létre.

- **const Navbar:** Létrehoz egy `Navbar` nevű változót, amely a komponens függvényét tárolja.
- **() =>:** Nyílfüggvény (arrow function), amely a komponens működését határozza meg.
- **return:** Visszaadja a komponens által megjelenítendő JSX-elemet.
- **div:** Egy HTML-elemet hoz létre.
- **className="navbar-kontener":** CSS-osztályt rendel a `div` elemhez. Reactben a HTML `class` attribútum helyett a `className` tulajdonságot használjuk.

### **A függvénykomponensek magyarázata**

A React függvénykomponensek olyan JavaScript-függvények, amelyek JSX-kódot adnak vissza, és ezáltal a felhasználói felület egy-egy részét jelenítik meg.

Fontosabb jellemzőik:

- Nevük általában nagybetűvel kezdődik.
- JSX-elemeket adnak vissza.
- Paraméterként `props` értékeket fogadhatnak.
- Hookok segítségével állapotot és egyéb React-funkciókat használhatnak.
- Más komponensekbe is beilleszthetők.

**Példa a komponens használatára:**

```jsx
function App() {
    return (
        <div>
            <Navbar />
        </div>
    );
}
```

A `<Navbar />` segítségével beillesztjük a navigációs sáv komponensét az `App` komponensbe.
