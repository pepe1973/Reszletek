Először is a **MagassagBtn** vezérlőelem **Properties** ablakában kattintsuk a villám ![kep_002.png](../kepek/kep_002.png) elemre (**Events**) majd keressük meg a **Click** eseményt (kékkel). Kattintsuk rá és várjuk meg amíg magától kitölti a **MagassagBtn_Click** szöveggel a másik oldalt és megnyitja a **Form1.cs** állományt.

![kep_001.png](../kepek/kep_001.png)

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
            // Kód...
        }

        private void TematikaCbox_SelectedIndexChanged(object sender, EventArgs e)
        {
            // Kód
        }

        private void MagassagBtn_Click(object sender, EventArgs e)
        {

        }
    }
}
```
