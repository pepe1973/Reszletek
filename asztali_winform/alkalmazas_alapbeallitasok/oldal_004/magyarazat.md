### **Az űrlap vezérlőelemei (Controls)**

A Windows Forms alkalmazásokban a vezérlőelemek (Controls) segítségével alakíthatjuk ki a grafikus felhasználói felületet (GUI). Ezek teszik lehetővé, hogy a felhasználó adatokat vigyen be, műveleteket indítson el, illetve információkat jelenítsen meg.

A vezérlőelemeket a Visual Studio **Toolbox (Eszköztár)** ablakából húzhatjuk az űrlapra (Form).

**Fontosabb vezérlőelemek:**

- **Label:** szövegek, feliratok megjelenítésére szolgál.
- **TextBox:** szöveges adatok bevitelére alkalmas.
- **Button:** gomb, amelyre kattintva műveletet indíthatunk.
- **CheckBox:** jelölőnégyzet, több egymástól független lehetőség kiválasztására.
- **RadioButton:** választógomb, amely egy csoporton belül egyetlen lehetőség kiválasztását teszi lehetővé.
- **ComboBox:** legördülő lista, amelyből egy értéket választhatunk.
- **ListBox:** listaelemek megjelenítésére és kiválasztására szolgál.
- **DataGridView:** adatok táblázatos megjelenítésére és szerkesztésére alkalmas.
- **PictureBox:** képek megjelenítésére szolgál.
- **NumericUpDown:** számértékek megadását teszi lehetővé növelő és csökkentő gombokkal.

**A vezérlőelemek fontosabb tulajdonságai:**

- `Name`: a vezérlőelem neve, amelyet a C# kódban használunk.
- `Text`: a vezérlőelemen megjelenő szöveg.
- `Size`: a vezérlőelem mérete.
- `Location`: a vezérlőelem elhelyezkedése az űrlapon.
- `Enabled`: meghatározza, hogy használható-e a vezérlőelem.
- `Visible`: meghatározza, hogy látható-e a vezérlőelem.

**Eseménykezelés (Events):**

A vezérlőelemekhez eseményeket rendelhetünk, amelyek valamilyen felhasználói művelet hatására következnek be.

Például egy gomb `Click` eseménye akkor fut le, amikor a felhasználó rákattint a gombra.
