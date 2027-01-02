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
            if (this.Ar <= Legolcsobb) Legolcsobb = this.Ar;
            if (this.Ar >= Legdragabb) Legdragabb = this.Ar;
        }

        // Statikus (osztályszintű) adattagok
        public static readonly List<LegoFigure> LegoLista = [];
        public static List<string> TematikaLista = [];
        public static int Legolcsobb = Int32.MaxValue;
        public static int Legdragabb = 0;

        // 3. Feladat
        public static void SzelsoertekSzamol()
        {
            Console.WriteLine("3.Feladat: ");
            Console.WriteLine("\tLegolcsóbb Lego figurák: ");
            var legolcsobbak = from figure in LegoLista
                            where figure.Ar == Legolcsobb
                            select figure;

            foreach (LegoFigure figure in legolcsobbak)
            {
                Console.WriteLine($"\t{figure.Nev}");
            }

            Console.WriteLine("\tLegdrágább Lego figurák: ");

            var legdragabbak = from figure in LegoLista
                            where figure.Ar == Legdragabb
                            select figure;

            foreach (LegoFigure figure in legdragabbak)
            {
                Console.WriteLine($"\t{figure.Nev}");
            }
        }
    }
}
```
