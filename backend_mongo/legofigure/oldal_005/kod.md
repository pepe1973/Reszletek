```js
// LegoFigureModel.js
const mongoose = require('mongoose');

const legoFigureScheme = new mongoose.Schema(
    {
        magyarNev: String,
        angolNev: String,
        ar: Number,
        magyarMegjegyzes: String,
        angolMegjegyzes: String,
        penznem: String,
        kep: String,
    },
    { timestamps: true },
);

const LegoFigureModel = mongoose.model('legofigure', legoFigureScheme);

module.exports = LegoFigureModel;
```
