```js
// dbConnection.js
const mongoose = require('mongoose');
const dns = require('node:dns');

dns.setServers(['8.8.8.8', '4.4.4.4']);

const dbConnect = async () => {
    try {
    } catch (error) {
        console.error(`Adatbáziscsatlakozás hiba: ${error.message}`);
    }
};
```
