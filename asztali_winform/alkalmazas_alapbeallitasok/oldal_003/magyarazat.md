### **A konzolos és a WinForms projekt összekapcsolása**

Egy C# megoldáson (Solution) belül lehetőségünk van több projekt létrehozására és összekapcsolására. Így a konzolos alkalmazásban elkészített osztályokat, metódusokat és adatkezelési logikát a Windows Forms alkalmazásban is felhasználhatjuk.

**1. A projektek elhelyezése**

A Visual Studio 2022 Solution Explorer ablakában mindkét projekt szerepeljen ugyanabban a megoldásban:

```plaintext
Solution
│
├── Lego_Konzol
│   ├── LegoFigure.cs
│   └── Program.cs
│
└── Lego_WinForm
    ├── Form1.cs
    └── Program.cs
```

**2. Projekt hivatkozás hozzáadása**

1. A Solution Explorerben kattintsunk jobb egérgombbal a `Lego_WinForm` projektre.
2. Válasszuk az **Add → Project Reference...** lehetőséget.
3. A megjelenő ablakban jelöljük ki a `Lego_Konzol` projektet.
4. Kattintsunk az OK gombra.

Ezzel a WinForms projekt hivatkozni tud a konzolos projektben található publikus osztályokra és metódusokra.

**3. A névtér használata**

A WinForms projekt megfelelő `.cs` fájljában adjuk hozzá a konzolos projekt névterét:

```csharp
using LegoKonzol;
```

Ezután például elérhetjük a `LegoFigure` osztály publikus tagjait.

### **Miért van szükség az összekapcsolásra?**

- **Kód újrafelhasználása:** nem kell újra megírni a konzolos alkalmazásban már elkészített osztályokat és metódusokat.
- **Közös adatkezelés:** a fájlbeolvasás, az adatok feldolgozása és a számítások mindkét alkalmazásban felhasználhatók.
- **Könnyebb fejlesztés:** a program működési logikája elkülönül a grafikus felülettől.
- **Kevesebb kódismétlés:** ugyanazt a programrészt több alkalmazás is használhatja.

**Fontos:** a projekt hivatkozása nem jelenti azt, hogy a két alkalmazás egyszerre fut. A WinForms alkalmazás a konzolos projekt kódját használja fel, de a saját grafikus felületén jeleníti meg az eredményeket. A konzolos projektben a `Program.cs` indítóprogramját nem kell meghívni.

A legjobb megoldás nagyobb alkalmazásoknál az, ha a közös osztályokat és adatkezelési logikát egy külön Class Library projektbe helyezzük, amelyre mindkét alkalmazás hivatkozhat.
