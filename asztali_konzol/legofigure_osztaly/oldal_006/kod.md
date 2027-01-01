```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace LegoKonzol
{
    public class LegoFigure
    {
        // Példányszintű adattagok (mezők)
        private int osszesDarabszam;
        private int eladottDarabszam;

        // Sima (null értéket nem kapó) Property-k
        public string? Nev { get; set; }
        public int Ar { get; set; }
        public string? Tematika { get; set; }
        public double Magassag { get; set; }
        public bool VanE { get; set; }

        // null értékeket is kapó Property-k
        public int? OsszesDarabszam
        {
            get { return osszesDarabszam; }
            set
            {
                if (value == null) osszesDarabszam = 0;
                else osszesDarabszam = (int)value;
            }
        }
        public int? EladottDarabszam
        {
            get { return eladottDarabszam; }
            set
            {
                if (value == null) eladottDarabszam = 0;
                else eladottDarabszam = (int)value;
            }
        }

        // Konstruktor
        public LegoFigure(string nev, int ar, string tem, double mag, bool vanE, int? od, int? ed)
        {

        }
    }
}
```
