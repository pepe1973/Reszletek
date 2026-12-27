### **A kód magyarázata**

```jsx
<NavLink to="/">Főoldal</NavLink>
<NavLink to="/lego-figures">Lego Figurák</NavLink>
```

A kód két navigációs menüpontot hoz létre a `NavLink` komponens segítségével.

- `<NavLink>`**:** A React Router navigációs komponense, amely lehetővé teszi az oldalak közötti újratöltés nélküli navigációt.
- `to="/"`**:** A főoldal útvonalát határozza meg.
- `to="/lego-figures"`**:** A LEGO figurákat megjelenítő oldal útvonalát határozza meg.
- **Főoldal, Lego Figurák:** A böngészőben megjelenő menüpontok feliratai.

**Működése:** A felhasználó a menüpontokra kattintva a megfelelő oldalra navigál. A `NavLink` automatikusan aktív állapotot biztosít az aktuális útvonalhoz tartozó menüpontnak, amely CSS segítségével külön megjelenítést kaphat.
