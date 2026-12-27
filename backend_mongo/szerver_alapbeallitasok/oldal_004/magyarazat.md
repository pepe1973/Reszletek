### **A kód magyarázata**

```json
{
    "name": "lego_backend",
    "version": "1.0.0",
    "description": "Lego projekt szerver oldala",
    "main": "server.js",
    "scripts": {
        "dev": "nodemon server.js",
        "start": "node server.js"
    },
    "keywords": ["express", "mongoose"],
    "author": "13/a",
    "license": "ISC",
    "type": "commonjs",
    "dependencies": {
        "cors": "^2.8.6",
        "dotenv": "^18.0.10",
        "express": "^5.3.0",
        "mongoose": "^9.13.1"
    },
    "devDependencies": {
        "nodemon": "^3.1.14"
    }
}
```

A `package.json` állomány a Node.js projekt legfontosabb beállításait és függőségeit tartalmazza.

- **name:** A projekt neve.
- **version:** A projekt verziószáma.
- **description:** A projekt rövid leírása.
- **main:** A projekt fő JavaScript-állománya.
- **scripts:** A projekt indításához használható parancsok.
    - `dev`: Fejlesztői indítás, nodemon használatával. Kódmódosítás esetén automatikusan újraindítja a szervert.
    - `start`: A szerver normál indítása Node.js segítségével.
- **keywords:** A projekthez kapcsolódó kulcsszavak.
- **author:** A projekt készítője.
- **license:** A projekt licencelésére vonatkozó információ.
- **type:** Meghatározza a JavaScript-modulok típusát. A `commonjs` a CommonJS modulrendszer használatát jelenti.
- **dependencies:** Az alkalmazás működéséhez szükséges csomagok.
- **devDependencies:** A fejlesztés során használt csomagok.

### **A package.json állomány**

A `package.json` a projekt központi konfigurációs állománya. Tartalmazza a projekt adatait, az indítási parancsokat és a felhasznált npm csomagok függőségeit, valamint azok verziókövetelményeit.

### **A package-lock.json állomány**

A `package-lock.json` automatikusan létrejövő állomány, amely pontosan rögzíti a telepített npm csomagok verzióit és azok további függőségeit.

Feladata, hogy a projekt különböző számítógépeken történő telepítésekor ugyanazok a csomagverziók kerüljenek felhasználásra. Ez biztosítja a fejlesztői környezetek közötti nagyobb összhangot.

**Fontos különbség:**

- `package.json`: Meghatározza, hogy milyen csomagokra van szüksége a projektnek.
- `package-lock.json`: Pontosan rögzíti, hogy mely csomagverziók és függőségek kerültek telepítésre.
