### **A kód magyarázata**

```bash
npm install cors dotenv express mongoose
```

Az `npm install` parancs a felsorolt npm csomagok telepítésére szolgál. A telepített csomagokat a projekt `node_modules` könyvtárában helyezi el, és rögzíti a függőségeket a **package.json** állományban.

### **A felhasznált npm csomagok**

- **cors:** Lehetővé teszi, hogy a különböző eredetű (pl. eltérő porton futó) frontend és backend alkalmazások kommunikálhassanak egymással. A CORS szabályozza, hogy mely külső eredetű kérések engedélyezettek.
- **dotenv:** Lehetővé teszi a `.env` állományban tárolt környezeti változók betöltését a `process.env` objektumba. Például adatbázis-kapcsolati adatok és portszámok tárolására használható.
- **express:** Egy Node.js keretrendszer, amely megkönnyíti a webszerverek és REST API-k létrehozását. Segítségével kezelhetjük a HTTP-kéréseket és -válaszokat, valamint az útvonalakat (route-okat).
- **mongoose:** Egy Node.js könyvtár, amely lehetővé teszi a MongoDB adatbázissal történő kommunikációt. Segítségével modelleket és sémákat hozhatunk létre, valamint kezelhetjük az adatbázisban tárolt dokumentumokat.
