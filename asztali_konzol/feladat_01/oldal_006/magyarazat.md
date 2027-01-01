### **A kód magyarázata**

```csharp
public static void LegofiguraSzamol()
{
    Console.WriteLine($"1.Feladat: A figurák száma: {LegoLista.Count}");
}
```

- `public static void` – Nyilvános, osztályszintű metódus, amely nem ad vissza értéket.
- `Legofiguraszamol()` – A metódus neve.
- `Console.WriteLine()` – Kiírja az eredményt a konzolra.
- `$"..."` – Interpolált szöveg, amely lehetővé teszi változók és kifejezések beillesztését.
- `LegoLista.Count` – Megadja a listában található LEGO figurák számát.

A metódus tehát megszámolja a lista elemeit, és megjeleníti az eredményt a konzolon.
