### **A kód magyarázata**

```jsx
import { NavLink } from 'react-router-dom';
import './Navbar.css';
```

- **Első sor:** A `react-router-dom` csomagból importáljuk a `NavLink` komponenst, amely segítségével újratöltés nélkül navigálhatunk az alkalmazás különböző oldalai között.
- **Második sor:** Betöltjük a `Navbar.css` fájlt, amely a navigációs sáv megjelenéséért felelős CSS-stílusokat tartalmazza.

### **A Link és NavLink közötti különbség**

Mindkét komponens a React Router része, és újratöltés nélküli navigációt biztosít a React alkalmazáson belül.

- **Link:** Egyszerű navigációra használjuk. A megadott útvonalra navigál, de önmagában nem biztosít aktív állapotjelzést.
- **NavLink:** A `Link` továbbfejlesztett változata. Felismeri, hogy az aktuális oldalhoz melyik navigációs hivatkozás tartozik, és aktív állapotot biztosít számára.

**Példa:**

```jsx
import { Link, NavLink } from 'react-router-dom';

<Link to="/home">Főoldal</Link>

<NavLink to="/lego-figures">
    LEGO figurák
</NavLink>
```

**Összefoglalva:** A `Link` általános navigációra, a `NavLink` pedig elsősorban menüpontokhoz használható, ahol fontos az aktuális oldal vizuális jelölése.
