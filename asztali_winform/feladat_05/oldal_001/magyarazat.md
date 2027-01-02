### **A kód magyarázata**

```csharp
using LegoKonzol;

namespace LegoWinForm
{
    public partial class LegoForm : Form
    {
        public static List<LegoFigure> LegoLista = [];

        public LegoForm()
        {
            InitializeComponent();
        }

        private void LegoForm_Load(object sender, EventArgs e)
        {

        }
    }
}
```

A kód létrehozza a Windows Forms alkalmazás fő űrlapját, és előkészíti a LEGO-figurák adatainak tárolását.

- `using LegoKonzol;`: elérhetővé teszi a konzolos projektben található osztályokat.
- `namespace LegoWinForm`: meghatározza a WinForms projekt névterét.
- `public partial class LegoForm : Form`: létrehozza a `LegoForm` osztályt, amely a `Form` osztályból származik.
- `partial`: lehetővé teszi, hogy az osztály több fájlban legyen definiálva. A felület elemeit a Visual Studio által generált `LegoForm.Designer.cs` fájl tartalmazza.
- `public static List<LegoFigure> LegoLista = [];`: létrehoz egy statikus, üres listát, amely LEGO-figurák objektumait tárolja.
- `public LegoForm()`: az űrlap konstruktora, amely az űrlap létrehozásakor lefut.
- `InitializeComponent()`: inicializálja az űrlap vezérlőelemeit és beállításait.
- `LegoForm_Load()`: az űrlap betöltésekor végrehajtódó eseménykezelő metódus. Itt helyezhetjük el az űrlap indulásakor szükséges műveleteket.

**A cél:** a WinForms alkalmazás előkészítése a LEGO-figurák adatainak kezelésére és grafikus megjelenítésére.
