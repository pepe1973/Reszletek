### **A kód magyarázata**

```js
const { ar } = req.params;
```

- `req.params` – Az Express kérésobjektumának tulajdonsága, amely az URL-ben megadott dinamikus útvonalparamétereket tartalmazza.
- `{ ar }` – Destrukturálással kiemeli az `ar` nevű tulajdonság értékét.
- `const ar` – Az azonosító értékét az `ar` változóban tárolja.

### **A req.params objektum magyarázata**

A `req.params` objektum az Expressben a végpont URL-jében megadott dinamikus paraméterek elérésére szolgál.

Például, ha az útvonal:

```js
app.get('/api/frontend-lego-szures/:ar', async (req, res) => {});
```

És a kérés URL-je:

```text
GET http://localhost:3600/api/frontend-lego-szures/8000
```

Akkor:

```js
req.params.ar; // "8000"
```

Az `ar` értéke alapértelmezés szerint szöveges (`string`) típusú.
