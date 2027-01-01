### Az osztályok (class) C# nyelvben

![osztalyok.png](../kepek/osztalyok.png)

A **class (osztály)** a C# objektumorientált programozásának egyik alapvető eleme. Az osztály egyfajta tervrajz, amely meghatározza, hogy az adott típusú objektum milyen **adatokkal (tulajdonságokkal)** és **műveletekkel (metódusokkal)** rendelkezzen.

Az osztály alapján objektumokat (példányokat) hozhatunk létre.

**Példa:**

```csharp
class Auto
{
    // Tulajdonságok
    public string Marka;
    public int Evjarat;

    // Metódus
    public void Inditas()
    {
        Console.WriteLine("Az autó elindult!");
    }
}
```

Objektum létrehozása:

```csharp
Auto auto1 = new Auto();

auto1.Marka = "BMW";
auto1.Evjarat = 2025;

auto1.Inditas();
```

- `class Auto`: létrehozza az Auto osztályt.
- `Marka`, `Evjarat`: az objektum adatait tárolják.
- `Inditas()`: az objektum egyik művelete.
- `new Auto()`: létrehoz egy új objektumot az osztály alapján.

![peldanyok.jpg](../kepek/peldanyok.jpg)

**A lényeg:** Az osztály a tervrajz, az objektum pedig az osztály alapján létrehozott konkrét példány.
