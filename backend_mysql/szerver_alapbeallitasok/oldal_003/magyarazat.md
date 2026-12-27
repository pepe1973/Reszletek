### **A kód magyarázata**

```bash
npm install -D nodemon
```

Az `npm install` parancs telepíti a megadott npm csomagot. A `-D` (vagy `--save-dev`) kapcsoló azt jelenti, hogy a csomag fejlesztői függőségként kerül bejegyzésre a **package.json** állományba, vagyis a `devDependencies` részbe.

### **A nodemon npm csomag**

A **nodemon** egy Node.js fejlesztést megkönnyítő eszköz, amely automatikusan újraindítja a Node.js alkalmazást, ha a forráskód valamelyik állománya módosul.

Használatával nem kell minden kódmódosítás után manuálisan leállítani és újraindítani a szervert. Különösen hasznos Express alapú backend alkalmazások fejlesztésekor.
