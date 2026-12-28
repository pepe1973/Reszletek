```js
// server.js
// Alapbeállítások...
// POST - új Lego figura létrehozása...
// PUT - Lego figura módosítása...
// DELETE - Lego figura törlése...

// Frontend - GET - az összes Lego figura lekérése
const cors = require('cors');
app.use(cors());

app.get('/api/frontend-lego-leker', async (req, res) => {
    try {
        const legoFigurak = await LegoFigureModel.find({});

        return res.status(200).json({ legoFigurak });
    } catch (error) {
        return res.status(500).json({ msg: `Adatlekérési hiba: ${error.message}` });
    }
});
```
