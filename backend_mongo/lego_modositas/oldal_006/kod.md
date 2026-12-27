```js
// server.js
// Alapbeállítások...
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

// PUT - Lego figura módosítása
app.put('/api/figure-update/:id', async (req, res) => {
    try {
        const { id } = req.params;

        const { magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem, kep } = req.body;

        await LegoFigureModel.findByIdAndUpdate(
            { _id: id },
            {
                $set: {
                    magyarNev,
                    angolNev,
                    ar,
                    magyarMegjegyzes,
                    angolMegjegyzes,
                    penznem,
                    kep,
                },
            },
        );

        return res.status(200).json({ msg: 'Sikeres módosítás!' });
    } catch (error) {
        return res.status(500).json({ msg: `Módosítási hiba: ${error.message}` });
    }
});
```
