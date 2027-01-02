### **A kód magyarázata**

```csharp
public static void StatisztikaKeszites()
{
    Console.WriteLine("4.Feladat: Értékesítési statisztika: ");
    Console.WriteLine($"\t{"Név",-20} | {"Összdarab",-10} | {"Eladott",-8} | {"Összeladás",10}");
}
```

A `StatisztikaKeszites()` metódus egy értékesítési statisztika fejlécét jeleníti meg a konzolon.

- `Console.WriteLine()`: kiírja a feladat megnevezését és a táblázat fejlécét.
- `\t`: tabulátorral beljebb kezdi a kiírást.
- A `$` jelzi az interpolált szöveg használatát.
- A fejlécben szereplő szövegek a táblázat oszlopainak elnevezései.

### **A formázott kiíratás magyarázata**

A kapcsos zárójelekben megadott negatív és pozitív számok az oszlopok szélességét és igazítását határozzák meg.

- `{"Név",-20}`: 20 karakter széles mezőben balra igazítja a szöveget.
- `{"Összdarab",-10}`: 10 karakter széles mezőben balra igazít.
- `{"Eladott",-8}`: 8 karakter széles mezőben balra igazít.
- `{"Összeladás",10}`: 10 karakter széles mezőben jobbra igazít.

**Fontos:** a negatív szám balra, a pozitív szám jobbra igazítást jelent. Ha a szöveg rövidebb a megadott szélességnél, a fennmaradó helyet szóközökkel tölti ki.
