### **A kód magyarázata**

```js
const { magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem, kep } = req.body;
```

A JavaScript objektumdestrukturálás (destructuring) segítségével a `req.body` objektumból kiemeljük a felsorolt tulajdonságokat, és azonos nevű változókban tároljuk az értékeiket.

Így a későbbiekben közvetlenül használhatjuk például a `magyarNev`, az `ar` vagy a `kep` változókat anélkül, hogy minden alkalommal a `req.body` objektumra kellene hivatkoznunk.

### **A req.body objektum magyarázata**

A `req.body` az Express.js kérésobjektumának (`req`) egyik tulajdonsága. A kliens által a HTTP-kérés törzsében (request body) elküldött adatokat tartalmazza.

Például egy új LEGO-figura adatai JSON formátumban érkezhetnek a szerverre.

Az `express.json()` middleware feldolgozza a beérkező JSON-adatokat, és elérhetővé teszi azokat a `req.body` objektumban.

**Példa:**

```js
const { magyarNev, ar } = req.body;

console.log(magyarNev);
console.log(ar);
```

Ebben a példában a LEGO-figura magyar nevét és árát emeljük ki a kérésből.

![kep_004.jpg](../kepek/kep_004.png)

Az ábra bemutatja az adatok útját:

1. A kliens elküldi a LEGO-figura adatait POST-kéréssel.
2. Az express.json() feldolgozza a JSON-adatokat, amelyek elérhetővé válnak a req.body objektumban.
3. Az objektumdestrukturálás segítségével az adatokat külön változókba emeljük ki.
