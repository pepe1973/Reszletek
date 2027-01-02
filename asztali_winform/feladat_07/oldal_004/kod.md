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
            MagassagTbox.Text = String.Empty;

            double minErtek = (double)MinNUD.Value;
            double maxErtek = (double)MaxNUD.Value;

            if (maxErtek < minErtek) MessageBox.Show("A max érték nem lehet kisebb, mint a min érték.");

            var koztesErtekek = from figure in LegoLista
                    where figure.Magassag >= minErtek && figure.Magassag <= maxErtek
                    select figure;

            string kiir = "";

            foreach (LegoFigure figure in koztesErtekek)
            {
                kiir += $"{figure.Nev}\r\n";
            }

            if (kiir.Length == 0)
            {
                MagassagTbox.Text = "Nincs ilyen figura!";
            }
            else
            {
                MagassagTbox.Text = kiir;
            }
        }
    }
}
```

![kep_003.png](../kepek/kep_003.png) <br />
![kep_004.png](../kepek/kep_004.png)
