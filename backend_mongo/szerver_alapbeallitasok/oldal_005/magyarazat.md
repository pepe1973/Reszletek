### **A projekt könyvtárszerkezete**

```text
Lego_backend/
│
├── models/
│   └── LegoFigureModel.js
│
├── node_modules/
│
├── utils/
│   └── dbConnection.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── rest.http
└── server.js
```

### **A mappák és állományok magyarázata**

**Mappák:**

- **models:** Az adatbázisban tárolt adatokhoz tartozó Mongoose modelleket tartalmazza. A modellek meghatározzák az adatok szerkezetét és kezelését.
- **node_modules:** A projektben telepített npm csomagokat és azok függőségeit tartalmazza.
- **utils:** A projektben több helyen felhasználható segédprogramokat és funkciókat tartalmazza.

**Állományok:**

- **LegoFigureModel.js:** A LEGO figurák adatbázismodelljét és adatszerkezetét határozza meg Mongoose segítségével.
- **dbConnection.js:** Az adatbázis-kapcsolat létrehozásáért és kezeléséért felelős JavaScript-állomány.
- **.env:** A projekt környezeti változóit tartalmazza, például a szerver portszámát és az adatbázis-kapcsolathoz szükséges adatokat.
- **.gitignore:** Meghatározza, hogy mely mappákat és állományokat hagyja figyelmen kívül a Git verziókezelő rendszer. Például a `node_modules` mappát és a `.env` állományt.
- **package.json:** A projekt adatait, beállításait, indítási parancsait és npm függőségeit tartalmazza.
- **package-lock.json:** Pontosan rögzíti a telepített npm csomagok verzióit és azok függőségeit.
- **rest.http:** HTTP-kérések tesztelésére szolgáló állomány. Segítségével közvetlenül a Visual Studio Code szerkesztőből küldhetünk GET, POST, PUT és DELETE kéréseket a backend szervernek. Ehhez telepíteni kell a **REST Client** extension-t a **Visual Studio Code**-ban.
- **server.js:** A backend alkalmazás központi JavaScript-állománya. Itt történik a szerver beállítása, az útvonalak (route-ok) kezelése és az alkalmazás elindítása.

**Összefoglalás:** A projekt mappaszerkezete elkülöníti az adatbázismodelleket, a segédprogramokat, a külső csomagokat és a szerver működéséhez szükséges beállításokat. Ez átláthatóbbá és könnyebben karbantarthatóvá teszi a backend alkalmazást.
