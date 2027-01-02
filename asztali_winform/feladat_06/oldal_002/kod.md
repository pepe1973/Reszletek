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
            string tematika = TematikaCbox.Text;
            TematikaTbox.Text = String.Empty;
            TematikaLbl.Text = tematika;
            string kiir = "";
        }
    }
}
```
