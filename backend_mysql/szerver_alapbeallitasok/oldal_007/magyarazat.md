### **A kód magyarázata**

```dotenv
PORT=3600
MYSQL_HOST='localhost'
MYSQL_USER='root'
MYSQL_PASSWORD=''
MYSQL_DATABASE='legofigures'
```

A `.env` állományban a Node.js alkalmazás működéséhez szükséges környezeti változókat tároljuk.

- **PORT=3600:** A backend szerver ezen a porton fog működni.
- **MYSQL_HOST='localhost':** A MySQL-adatbázis szerverének címe. A `localhost` azt jelenti, hogy az adatbázis a saját számítógépünkön fut.
- **MYSQL_USER='root':** A MySQL-adatbázishoz használt felhasználónév.
- **MYSQL_PASSWORD='':** A MySQL-felhasználó jelszava. Az üres érték azt jelenti, hogy jelenleg nincs megadva jelszó.
- **MYSQL_DATABASE='legofigures':** A használni kívánt adatbázis neve.

### **A .env állomány magyarázata**

A `.env` egy egyszerű szöveges konfigurációs fájl, amelyben az alkalmazás működéséhez szükséges beállításokat és érzékeny adatokat tárolhatjuk.

Előnyei:

- A konfigurációs adatok elkülönülnek a program forráskódjától.
- Ugyanaz a program különböző környezetekben eltérő beállításokkal működhet.
- Az adatbázis jelszavát nem kell közvetlenül a forráskódban megadni.

### **A környezeti változók magyarázata**

A környezeti változók olyan névvel és értékkel rendelkező beállítások, amelyeket a program futás közben használhat fel.

A `dotenv` npm csomag segítségével a `.env` fájlban megadott értékeket betölthetjük a Node.js alkalmazásba:

```javascript
require('dotenv').config();
```

Ezután az értékek a `process.env` objektumon keresztül érhetők el:

```javascript
const port = process.env.PORT;
const host = process.env.MYSQL_HOST;
const database = process.env.MYSQL_DATABASE;
```

**Fontos:** A `.env` fájlt érdemes felvenni a `.gitignore` állományba, hogy a benne tárolt érzékeny adatok ne kerüljenek fel a GitHubra.
