### **A kód magyarázata**

```csharp
string tematika = TematikaCbox.Text;
TematikaTbox.Text = String.Empty;
TematikaLbl.Text = tematika;
string kiir = "";
```

A kód eltárolja a ComboBoxban kiválasztott tematika nevét, törli a TextBox tartalmát, majd megjeleníti a kiválasztott tematikát a Label vezérlőelemen.

- `TematikaCbox.Text`: kiolvassa a ComboBoxban megjelenő szöveget.
- `string tematika`: eltárolja a kiválasztott tematika nevét.
- `String.Empty`: egy üres szöveget jelent, ezzel törli a TextBox tartalmát.
- `TematikaLbl.Text`: beállítja a Label vezérlőelem megjelenített szövegét.
- `string kiir = "";`: létrehoz egy üres szöveges változót, amelybe később a kiírandó adatokat gyűjthetjük.
