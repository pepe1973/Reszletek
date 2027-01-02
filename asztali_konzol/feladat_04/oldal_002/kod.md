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
        // Konstruktor...
        // Statikus (osztályszintű) adattagok...

        // 4. Feladat
        public static void StatisztikaKeszites()
        {
            Console.WriteLine("4.Feladat: Értékesítési statisztika: ");
            Console.WriteLine($"\t{"Név",-20} | {"Összdarab",-10} | {"Eladott",-8} | {"Összeladás",10}");

            foreach (LegoFigure figure in LegoLista)
            {
                if (figure.VanE && figure.EladottDarabszam != 0)
                {
                    int? osszEladas = figure.Ar * figure.EladottDarabszam;
                    Console.WriteLine($"\t{figure.Nev,-20} | {figure.OsszesDarabszam,-10} | {figure.EladottDarabszam,-8} | {osszEladas,10}Ft");
                }
            }
        }
    }
}
```
