```js
// server.js
// Alapbeállítások...
// POST - új Lego figura létrehozása...
// PUT - Lego figura módosítása...

// DELETE - Lego figura törlése
app.delete('/api/figure-delete/:id', async (req, res) => {
    try {
        const { id } = req.params;

        await pool.query('DELETE FROM legofigurak WHERE legoId = ?', [id]);

        return res.status(200).json({ msg: 'Sikeres törlés!' });
    } catch (error) {
        return res.status(500).json({ msg: `Törlési hiba: ${error.message}` });
    }
});
```
