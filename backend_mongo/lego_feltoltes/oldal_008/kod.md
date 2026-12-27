```js
// server.js
const dotenv = require('dotenv');
dotenv.config();

const express = require('express');
const app = express();

const dbConnect = require('./utils/dbConnection.js');
const PORT = process.env.PORT || 3600;

dbConnect()
    .then(() => {
        console.log('Sikeres adatbáziscsatlakozás!');
        app.listen(PORT, () => {
            console.log(`http://localhost:${PORT}/api`);
        });
    })
    .catch((error) => {
        console.error(`Kezdési hiba: ${error.message}`);
    });

// POST - új Lego figura létrehozása
const LegoFigureModel = require('./models/LegoFigureModel.js');

app.use(express.json());

app.post('/api/new-figure', async (req, res) => {
    try {
        const { magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem, kep } = req.body;

        const newLegoFigure = new LegoFigureModel({
            magyarNev,
            angolNev,
            ar,
            magyarMegjegyzes,
            angolMegjegyzes,
            penznem,
            kep,
        });

        await newLegoFigure.save();

        return res.status(201).json({ msg: 'Sikeres feltöltés!' });
    } catch (error) {
        return res.status(500).json({ msg: `Feltöltési hiba: ${error.message}` });
    }
});
```
