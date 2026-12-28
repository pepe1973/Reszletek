### **A kód magyarázata**

```jsx
import { useEffect, useState } from 'react';
import './LegoFigures.css';
```

- Az első sor importálja a React két beépített hookját: a `useEffect` és a `useState` függvényeket.
- A `useEffect` segítségével mellékhatásokat kezelhetünk, például adatokat tölthetünk le a szerverről.
- A `useState` segítségével állapotváltozókat hozhatunk létre és kezelhetünk.
- A második sor betölti a `LegoFigures.css` fájlt, amely az oldal megjelenését szabályozza.

### **Hookok a Reactben**

A hookok olyan speciális React-függvények, amelyek segítségével a függvénykomponensekben használhatjuk a React különböző funkcióit.

- **useState:** állapotváltozók létrehozására és módosítására szolgál.
- **useEffect:** mellékhatások kezelésére használható, például adatlekérésre vagy eseményfigyelésre.
- **useRef:** olyan érték tárolására alkalmas, amelynek módosítása nem indít újrarenderelést.
- **useMemo:** számítások eredményének gyorsítótárazására használható.

A hookokat a komponensek legfelső szintjén kell meghívni, nem feltételes utasításokban vagy ciklusokban.
