### **A kód magyarázata**

```jsx
import albus from '/images/albus-dumbledore.jpg';
import molly from '/images/molly-weasley.jpg';
import './Home.css';
```

- Az első sor importálja az Albus Dumbledore-hoz tartozó képet, amely az `albus` változón keresztül használható fel.
- A második sor importálja Molly Weasley képét, amely a `molly` változón keresztül érhető el.
- A harmadik sor betölti a `Home.css` fájlt, amely a komponens megjelenéséért felelős stílusokat tartalmazza.

### **Képek importálása React alkalmazásban**

A `public` mappában található képek közvetlenül, útvonal megadásával érhetők el. A `/images/` az `images` mappára hivatkozik.

A képek JSX-ben például így jeleníthetők meg:

```jsx
<img src={albus} alt="Albus Dumbledore" />
<img src={molly} alt="Molly Weasley" />
```

Az `import` segítségével a képek változóként használhatók fel a komponensben.
