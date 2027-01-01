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
        }

        // Statikus (osztályszintű) adattagok
        public static readonly List<LegoFigure> LegoLista = [];

        public static void ListaFeltolt(string filenev)
        {
            using StreamReader sr = new(filenev, Encoding.UTF8);

            string? elsoSor = sr.ReadLine();

            while (!sr.EndOfStream)
            {

            }
        }
    }
}
```
