### **A kód magyarázata**

```jsx
export default Home;
```

Az utasítás segítségével exportáljuk a `Home` komponenst, így más JavaScript-fájlokban is felhasználhatóvá válik.

### **A függvény exportálásának magyarázata**

Az `export default` a JavaScript modulrendszerének része. Segítségével egy fájlból egyetlen alapértelmezett értéket exportálhatunk.

**Példa az importálásra:**

```jsx
import Home from './pages/Home/Home.jsx';
```

- Az `import` betölti a másik fájlból exportált komponenst.
- A `Home` a komponens importáláskor megadott neve.
- Az elérési útvonal megadja, hogy melyik fájlból történik az importálás.

**Fontos:** Az `export default` esetében az importáláskor nem kötelező ugyanazt a nevet használni, mint amivel exportáltuk a komponenst.
