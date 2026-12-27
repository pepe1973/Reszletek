### **A kód magyarázata**

```bash
npm install react-router-dom
```

A parancs segítségével telepítjük a `react-router-dom` npm csomagot a React projektünkbe. A csomag lehetővé teszi, hogy az alkalmazáson belül különböző oldalakat és útvonalakat hozzunk létre, valamint azok között navigáljunk.

### **A react-router-dom rövid magyarázata**

A **React Router DOM** egy React alkalmazásokhoz használható útvonalkezelő könyvtár.

Segítségével:

- Több oldalt hozhatunk létre egyetlen React alkalmazáson belül.
- Meghatározhatjuk az egyes oldalakhoz tartozó URL-címeket.
- Az oldalak között újratöltés nélkül navigálhatunk.
- Dinamikus útvonalakat és beágyazott útvonalakat is létrehozhatunk.

**Fontosabb elemei:**

- **BrowserRouter:** Biztosítja az útvonalkezelés működését a böngészőben.
- **Routes:** Összefogja az alkalmazás útvonalait.
- **Route:** Egy adott URL-hez rendeli hozzá a megjelenítendő komponenst.
- **Link:** Újratöltés nélküli navigációt biztosít az oldalak között.
- **NavLink:** A `Link` továbbfejlesztett változata, amely az aktuális útvonal alapján aktív állapotot is jelezhet.
