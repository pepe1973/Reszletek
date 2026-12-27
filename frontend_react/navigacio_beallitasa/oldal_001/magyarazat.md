## A Navbar könyvtárstruktúrája

```plaintext
components/
│
├── Navbar/
    ├── Navbar.css
    └── Navbar.jsx
```

A `components` mappa az alkalmazás újrafelhasználható React-komponenseit tartalmazza.

- **Navbar/:** A navigációs sávhoz tartozó fájlokat külön mappában tároljuk.
- **Navbar.jsx:** A navigációs sáv React-komponensét tartalmazza. Itt határozzuk meg a megjelenő menüpontokat és azok működését.
- **Navbar.css:** A navigációs sáv megjelenéséért felelős CSS-stílusokat tartalmazza, például a színeket, méreteket, elrendezést és betűtípusokat.

**Előnye:** A komponenshez tartozó megjelenítési és működési kód külön fájlban található, így a projekt könnyebben áttekinthető és karbantartható.
