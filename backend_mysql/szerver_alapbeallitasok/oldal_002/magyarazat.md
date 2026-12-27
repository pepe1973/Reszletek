### **A kód magyarázata**

```bash
npm install cors dotenv express mysql2
```

Az `npm install` parancs segítségével a felsorolt npm csomagokat telepítjük a Node.js projektünkbe. A csomagok bekerülnek a `package.json` fájl `dependencies` részébe, a tényleges fájljaik pedig a `node_modules` mappába.

### **A telepített npm csomagok magyarázata**

- **cors:** Lehetővé teszi, hogy a különböző eredetű (például eltérő porton futó) frontend és backend alkalmazások kommunikálhassanak egymással. A CORS-szabályok beállítására szolgál.
- **dotenv:** A környezeti változók `.env` fájlból történő beolvasására szolgál. Segítségével például az adatbázis-kapcsolat adatait külön fájlban tárolhatjuk.
- **express:** Node.js keretrendszer, amellyel webes szervereket, API-kat és HTTP-végpontokat hozhatunk létre.
- **mysql2:** MySQL-adatbázisokhoz való kapcsolódást és SQL-lekérdezések végrehajtását teszi lehetővé Node.js alkalmazásokból. Támogatja az aszinkron, Promise-alapú működést is.
