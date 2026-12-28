### **A kód magyarázata**

```jsx
const response = await fetch('http://localhost:3600/api/frontend-lego-leker');
```

- A `fetch()` segítségével HTTP-kérést küldünk a backend szervernek.
- Az URL a `localhost:3600` címen futó backend `/api/frontend-lego-leker` végpontjára mutat.
- A `fetch()` alapértelmezés szerint GET kérést küld, amelynek célja az adatok lekérése.
- Az `await` megvárja, amíg a szerver válaszol.
- A `response` változó eltárolja a szervertől kapott HTTP-választ.

### **A fetch() függvény**

A `fetch()` egy beépített JavaScript-függvény, amellyel HTTP-kéréseket küldhetünk szervereknek, és kommunikálhatunk API-végpontokkal.

- **GET:** adatok lekérése.
- **POST:** új adatok küldése.
- **PUT:** meglévő adatok módosítása.
- **DELETE:** adatok törlése.

A `fetch()` egy Promise objektumot ad vissza, ezért gyakran `async/await` segítségével használjuk.

**Fontos:** A `fetch()` akkor is sikeres Promise-szal térhet vissza, ha a szerver például 404-es vagy 500-as HTTP-státuszkódot küld. Ezért a válasz sikerességét a `response.ok` tulajdonsággal is ellenőrizhetjük.
