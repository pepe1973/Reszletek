```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace LegoKonzol
{
    public class LegoFigure
    {
        // Példányszintű adattagok (mezők)...
        // Sima (null értéket nem kapó) Property-k...
        // null értékeket is kapó Property-k...

        // Konstruktor
        public LegoFigure(string nev, int ar, string tem, double mag, bool vanE, int? od, int? ed)
        {
            this.Nev = nev;
            this.Ar = ar;
            this.Tematika = tem;
            this.Magassag = mag;
            this.VanE = vanE;
            this.OsszesDarabszam = od;
            this.EladottDarabszam = ed;
            LegoSzam++;
            if (!TematikaLista.Contains(this.Tematika)) TematikaLista.Add(this.Tematika);
        }

        // Statikus (osztályszintű) adattagok
        public static readonly List<LegoFigure> LegoLista = [];
        public static List<string> TematikaLista = [];

        // 2. Feladat
        public static void TematikaFelsorol()
        {
            Console.WriteLine("2.Feladat: ");

            foreach (string tematika in TematikaLista)
            {
                Console.WriteLine($"\t{tematika}");
            }
        }
    }
}
```
