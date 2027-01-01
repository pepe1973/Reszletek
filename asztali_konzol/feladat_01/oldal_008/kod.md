```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.IO;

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
        }

        // Statikus (osztályszintű) adattagok
        public static readonly List<LegoFigure> LegoLista = [];

        public static void ListaFeltolt(string filenev)
        {
            using StreamReader sr = new(filenev, Encoding.UTF8);

            string? elsoSor = sr.ReadLine();

            while (!sr.EndOfStream)
            {
                string? sor = sr.ReadLine();

                if (sor != null)
                {
                    string[] tomb = sor.Split(';');
                    string nev = tomb[0];
                    int ar = Int32.Parse(tomb[1]);
                    string tem = tomb[2];
                    double mag = Double.Parse(tomb[3]);
                    bool vanE = Boolean.Parse(tomb[4]);
                    int? od = string.IsNullOrWhiteSpace(tomb[5]) ? null : Int32.Parse(tomb[5]);
                    int? ed = string.IsNullOrWhiteSpace(tomb[6]) ? null : Int32.Parse(tomb[6]);
                    LegoFigure lf = new(nev, ar, tem, mag, vanE, od, ed);
                    LegoLista.Add(lf);
                }
            }
        }

        // 1. Feladat
        public static int LegoSzam = 0;

        public static void LegofiguraSzamol()
        {
            Console.WriteLine($"1.Feladat: A figurák száma: {LegoSzam}");
        }
    }
}
```
