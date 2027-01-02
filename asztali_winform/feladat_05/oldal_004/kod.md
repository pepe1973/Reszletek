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

            foreach (LegoFigure item in LegoLista)
            {
                ListViewItem lvi = new(item.Nev);
                lvi.SubItems.Add(item.Ar.ToString());
                lvi.SubItems.Add(item.Tematika);
                lvi.SubItems.Add(item.Magassag.ToString());
                lvi.SubItems.Add(item.VanE.ToString());
                lvi.SubItems.Add(item.OsszesDarabszam.ToString());
                lvi.SubItems.Add(item.EladottDarabszam.ToString());
                LegokLv.Items.Add(lvi);
            }

            foreach (string tematika in LegoFigure.TematikaLista)
            {
                TematikaCbox.Items.Add(tematika);
            }
        }
    }
}
```

![kep_003.png](../kepek/kep_003.png)
