### **A kód magyarázata**

```http
Send Request
POST http://localhost:3600/api/new-figure HTTP/1.1
Content-Type: application/json

{
    "magyarNev": "Newt Scamander - Sötétnarancs mellény",
    "angolNev": "Newt Scamander - Dark Orange Vest",
    "ar": 7990,
    "magyarMegjegyzes": "Utolsó darabok!",
    "angolMegjegyzes": "Last pieces!",
    "penznem": "forint",
    "kep": "newt-scamander.jpg"
}
```

A kód egy HTTP POST-kérést küld az Express.js szervernek, amelynek segítségével egy új LEGO-figura adatait tölthetjük fel a MongoDB-adatbázisba.

- `Send request` – ezzel küldjök el az adatokat feldolgozásra.
- `POST` – a HTTP-kérés típusa, új adat létrehozására szolgál.
- `http://localhost:3600` – a helyi szerver címe és portja.
- `/api/new-figure` – a szerveren meghatározott végpont.
- `HTTP/1.1` – a HTTP-protokoll verziója.
- `Content-Type: application/json` – jelzi, hogy a kérés törzse JSON formátumú adatokat tartalmaz.
- A kapcsos zárójelek között található az új LEGO-figura összes adata.

### **A rest.http fájl működése**

A `rest.http` egy Visual Studio Code-ban használható HTTP-kéréseket tartalmazó fájl, amelyet a REST Client bővítmény segítségével futtathatunk.

Lehetővé teszi, hogy közvetlenül a szerkesztőből teszteljük a backend API-végpontjait anélkül, hogy külön frontend alkalmazást kellene készítenünk.

**Működése:**

1. Megírjuk a HTTP-kérést a `rest.http` fájlban.
2. A kérés felett megjelenő **Send Request** lehetőségre kattintunk.
3. A REST Client elküldi a kérést a megadott szervernek.
4. A szerver feldolgozza a kérést, és végrehajtja a megfelelő műveletet.
5. A Visual Studio Code megjeleníti a szerver válaszát, a státuszkódot és a visszaküldött adatokat.

Megjegyzés: A REST Client egy külön telepíthető Visual Studio Code-bővítmény.
