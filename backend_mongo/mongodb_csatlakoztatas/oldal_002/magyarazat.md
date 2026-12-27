### **A kód magyarázata**

```js
const dns = require('node:dns');
```

- A `require('node:dns')` betölti a Node.js beépített `dns` modulját.
- A `const dns` változóban eltároljuk a betöltött modult.
- A `dns` változón keresztül érjük el a DNS-lekérdezésekhez szükséges függvényeket.

### **Mi az a DNS Node.js csomag?**

A **DNS (Domain Name System)** a tartománynevek (domain nevek) és az IP-címek közötti átváltást teszi lehetővé.

A Node.js `dns` modulja beépített modul, tehát nem szükséges külön telepíteni az npm segítségével.

Segítségével:

- Lekérdezhetjük egy domain névhez tartozó IP-címet.
- Meghatározhatjuk egy IP-címhez tartozó domain nevet.
- Ellenőrizhetjük a DNS-rekordokat.
- Elvégezhetünk DNS-feloldást.

**Röviden:** a `dns` modul segítségével a Node.js alkalmazás domain neveket oldhat fel IP-címekké, illetve különböző DNS-lekérdezéseket hajthat végre.
