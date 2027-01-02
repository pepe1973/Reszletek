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

            foreach (LegoFigure figure in LegoLista)
            {

                if (figure.Tematika == tematika)
                {
                    kiir += $"{figure.Nev}\r\n";
                }

            }

            TematikaLbl.Visible = true;
            TematikaTbox.Visible = true;
            TematikaTbox.Text = kiir;
        }
    }
}
```

![kep_003.png](../kepek/kep_003.png)
