### **A kód magyarázata**

```csharp
public static int Legolcsobb = Int32.MaxValue;
public static int Legdragabb = 0;
```

A két statikus változó a LEGO-figurák közül a legolcsóbb és a legdrágább figura árának tárolására szolgál.

- `public static int`: más osztályokból is elérhető, egész szám típusú statikus változó.
- `Legolcsobb`: kezdeti értéke az `Int32.MaxValue`, vagyis a legnagyobb tárolható egész szám. Így az első figurák áránál kisebb értéket kaphat.
- `Legdragabb`: kezdeti értéke `0`, amelyet a figurák áránál nagyobb értékekkel lehet frissíteni.

**A cél:** a lista feldolgozása során meghatározni a legolcsóbb és a legdrágább LEGO-figura árát.
