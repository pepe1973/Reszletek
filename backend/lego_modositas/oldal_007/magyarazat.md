### **A kód magyarázata**

```http
Send Request
PUT http://localhost:3600/api/figure-update/6b1e4a8eef7c1a9f9a3a0724 HTTP/1.1
Content-Type: application/json

{
    "magyarNev": "Molly Weasley",
    "angolNev": "Molly Weasley",
    "ar": 7990,
    "magyarMegjegyzes": "Elfogyott!",
    "angolMegjegyzes": "Sold out!",
    "penznem": "forint",
    "kep": "molly-weasley.jpg"
}
```

- `Send request` – ezzel küldjök el az adatokat feldolgozásra.
- `PUT` – Meglévő LEGO-figura adatainak módosítására szolgáló HTTP-metódus.
- `http://localhost:3600` – A helyi szerver címe és portszáma.
- `/api/figure-update/6b1e4a8eef7c1a9f9a3a0724` – A módosítást végző API-végpont. Az URL végén található MongoDB-azonosító határozza meg, melyik dokumentumot kell módosítani.
- `HTTP/1.1` – A HTTP-protokoll verziója.
- `Content-Type: application/json` – Jelzi, hogy a kérés törzse JSON-formátumú adatokat tartalmaz.
- **JSON-adatok** – A módosítandó LEGO-figura új adatait tartalmazzák.

### **A rest.http fájl működése**

A `rest.http` fájlban HTTP-kéréseket írhatunk le, amelyeket a Visual Studio Code-ban a **REST Client** bővítmény segítségével közvetlenül elküldhetünk a szervernek.

- `Send Request` – A kijelölt HTTP-kérést elküldi a megadott szervernek.
- A szerver feldolgozza a PUT-kérést, megkeresi az azonosító alapján a megfelelő LEGO-figurát, majd módosítja az adatait.
- A REST Client megjeleníti a szerver válaszát és a HTTP-státuszkódot.

A `rest.http` fájl tehát lehetővé teszi az API-végpontok tesztelését anélkül, hogy külön frontend alkalmazást kellene készítenünk.
