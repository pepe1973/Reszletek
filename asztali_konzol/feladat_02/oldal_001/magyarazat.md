### **A kód magyarázata**

```csharp
public static List<string> TematikaLista = [];
```

A `TematikaLista` egy **statikus, publikus lista**, amely `string` típusú szöveges értékek tárolására szolgál.

- `public`: más osztályokból is elérhető.
- `static`: az osztályhoz tartozik, példányosítás nélkül használható.
- `List<string>`: szöveges elemeket tároló lista.
- `[]`: létrehoz egy üres listát, amelyhez később elemeket adhatunk hozzá.

**Például:**

```csharp
TematikaLista.Add("Harry Potter");
TematikaLista.Add("Star Wars");
```

A lista így két tematika nevét tárolja.
