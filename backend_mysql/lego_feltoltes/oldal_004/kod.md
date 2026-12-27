```js
// server.js
const dotenv = require('dotenv');
dotenv.config();

const express = require('express');
const app = express();

const pool = require('./utils/dbConnection.js');

const PORT = process.env.PORT || 3600;

app.listen(PORT, () => {
    console.log(`http://localhost:${PORT}/api`);
});

// POST - új Lego figura létrehozása
app.use(express.json());

app.post('/api/new-figure', async (req, res) => {
    try {
        const { magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem, kep } = req.body;
    } catch (error) {
        return res.status(500).json({ msg: `Feltöltési hiba: ${error.message}` });
    }
});
```
