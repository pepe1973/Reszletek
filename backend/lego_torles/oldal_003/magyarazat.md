### **A kód magyarázata**

```js
const { id } = req.params;
```

- `req.params` – Az Express kérésobjektumának tulajdonsága, amely az URL-ben megadott dinamikus útvonalparamétereket tartalmazza.
- `{ id }` – Destrukturálással kiemeli az `id` nevű tulajdonság értékét.
- `const id` – Az azonosító értékét az `id` változóban tárolja.

### **A req.params objektum magyarázata**

A `req.params` objektum az Expressben a végpont URL-jében megadott dinamikus paraméterek elérésére szolgál.

Például, ha az útvonal:

```js
app.delete('/api/figure-delete/:id', async (req, res) => {});
```

És a kérés URL-je:

```text
DELETE http://localhost:3600/api/figure-delete/605
```

Akkor:

```js
req.params.id; // "605"
```

Az `id` értéke alapértelmezés szerint szöveges (`string`) típusú.

![kep_003.png](../kepek/kep_003.png)
