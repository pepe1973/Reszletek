```js
// LegoFigureModel.js
const mongoose = require('mongoose');

const legoFigureScheme = new mongoose.Schema();

const LegoFigureModel = mongoose.model('legofigure', legoFigureScheme);
```
