### **A kód magyarázata**

```csharp
string? elsoSor = sr.ReadLine();

while (!sr.EndOfStream)
{

}
```

- `sr.ReadLine()` – Beolvassa a fájl első sorát, és eltárolja az `elsoSor` változóban.
- `string?` – A változó `null` értéket is felvehet, például ha a fájl üres.
- `sr.EndOfStream` – Ellenőrzi, hogy elérte-e az olvasás a fájl végét.
- `!sr.EndOfStream` – A `!` tagadás miatt a ciklus addig fut, amíg még nem értük el a fájl végét.
- `while`**&#x20;ciklus** – Lehetővé teszi a fájl további sorainak egymás utáni feldolgozását.

**Fontos:** Az első sort a ciklus előtt olvassuk be, ezért a ciklus már a második sortól folytathatja a feldolgozást.
