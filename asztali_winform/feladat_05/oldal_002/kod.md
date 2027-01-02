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
            LegoFigure.ListaFeltolt("lego_figurak.txt");
            LegoLista = LegoFigure.LegoLista;
        }
    }
}
```
