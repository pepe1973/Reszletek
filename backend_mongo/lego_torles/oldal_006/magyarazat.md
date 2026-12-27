### **A kód magyarázata**

```http
Send Request
DELETE http://localhost:3600/api/figure-delete/6b1e4ac5ef7c1a9f9a3a0725 HTTP/1.1
```

- `Send Request` – ezzel küldjök el az adatokat feldolgozásra.
- `DELETE`: HTTP-metódus, amely egy meglévő adatbázisrekord törlésére szolgál.
- `localhost:3600`: A helyi Node.js szerver címe és portszáma.
- `/api/figure-delete/`: A LEGO-figura törlésére szolgáló végpont.
- `6b1e4ac5ef7c1a9f9a3a0725`: A törlendő LEGO-figura egyedi MongoDB-azonosítója.
- `HTTP/1.1`: A HTTP-protokoll verziója.

### **2. A rest.http működése**

A `rest.http` fájlban HTTP-kéréseket írhatunk és tesztelhetünk közvetlenül a Visual Studio Code-ban, a **REST Client** bővítmény segítségével.

- A `DELETE` kérés a megadott URL-re küldődik.
- A **Send Request** lehetőségre kattintva elindíthatjuk a kérést.
- A szerver végrehajtja a törlést, majd HTTP-választ küld vissza.
- A válaszban ellenőrizhetjük, hogy sikeres volt-e a törlési művelet.
