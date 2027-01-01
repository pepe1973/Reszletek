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
    }
}
```
