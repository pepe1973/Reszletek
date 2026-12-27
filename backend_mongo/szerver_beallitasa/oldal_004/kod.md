```js
// server.js
const dotenv = require('dotenv');
dotenv.config();

const express = require('express');
const app = express();

const dbConnect = require('./utils/dbConnection.js');
const PORT = process.env.PORT || 3600;

dbConnect()
    .then(() => {})
    .catch((error) => {
        console.error(`Kezdési hiba: ${error.message}`);
    });
```
