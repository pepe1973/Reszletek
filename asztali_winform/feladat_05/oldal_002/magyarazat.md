### **A kód magyarázata**

```csharp
LegoFigure.ListaFeltolt("lego_figurak.txt");
LegoLista = LegoFigure.LegoLista;
```

A kód betölti a LEGO-figurák adatait a szöveges fájlból, majd átadja azokat a WinForms alkalmazás saját listájának.

- `ListaFeltolt()`: beolvassa a `lego_figurak.txt` fájl tartalmát, és feltölti a konzolos projekt `LegoLista` listáját.
- `LegoLista = LegoFigure.LegoLista;`: a WinForms projekt `LegoLista` változója átveszi a konzolos projekt listájára mutató referenciát.

**Fontos:** nem történik új lista létrehozása vagy az elemek másolása. Mindkét változó ugyanarra a listára hivatkozik, így a lista módosításai mindkét helyen láthatók.
