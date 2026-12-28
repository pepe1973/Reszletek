```js
// server.js
// Alapbeállítások...
// POST - új Lego figura létrehozása...
// PUT - Lego figura módosítása...
// DELETE - Lego figura törlése...
// Frontend - GET - az összes Lego figura lekérése...

// Frontend - GET - Lego figurák szűrése árra
app.get('/api/frontend-lego-szures/:ar', async (req, res) => {
    try {
        const { ar } = req.params;

        const legoFigurak = await LegoFigureModel.find({ ar: { $gte: ar } });

        return res.status(200).json({ legoFigurak });
    } catch (error) {
        return res.status(500).json({ msg: `Adatlekérési hiba: ${error.message}` });
    }
});
```
