### **A kód magyarázata**

```js
const express = require('express');
const app = express();
```

- `require('express')`: betölti az Express npm csomagot, amely segítségével Node.js alapú webszervert és API-t készíthetünk.
- `express()`: létrehoz egy Express alkalmazást.
- `app`: az Express alkalmazást tároló változó, amelyen keresztül beállíthatjuk a szerver működését, az útvonalakat és a különböző middleware-eket.

### **Az Express npm csomag**

Az **Express** egy népszerű, Node.js-hez használható webszerver-keretrendszer. Megkönnyíti a HTTP-kérések kezelését, az útvonalak (route-ok) létrehozását és a REST API-k elkészítését.

Telepítése:

```bash
npm install express
```

### **Az app objektum**

Az `app` az Express alkalmazás példánya. Ezen keresztül állíthatjuk be a szerver működését.

Néhány gyakran használt metódusa:

- `app.get()` – GET-kérések kezelése.
- `app.post()` – POST-kérések kezelése.
- `app.put()` – PUT-kérések kezelése.
- `app.delete()` – DELETE-kérések kezelése.
- `app.use()` – middleware-ek regisztrálása.
- `app.listen()` – elindítja a szervert egy megadott porton.
