### **A NoSQL adatbázisok**

A **NoSQL adatbázisok** olyan adatbázisok, amelyek nem kizárólag a hagyományos, táblázatos relációs adatmodellt használják. Az adatok tárolása történhet például dokumentumok, kulcs-érték párok, gráfok vagy oszlopcsaládok formájában.

A NoSQL adatbázisok egyik legfontosabb jellemzője, hogy rugalmas adatszerkezetet biztosítanak. Nem feltétlenül szükséges minden rekordnak azonos szerkezettel rendelkeznie.

A legismertebb dokumentumorientált NoSQL adatbázis a **MongoDB**.

### **A MongoDB felépítése**

A MongoDB dokumentumorientált adatbázis-kezelő rendszer. Az adatokat JSON-szerű, valójában BSON formátumú dokumentumokban tárolja.

A MongoDB felépítése hierarchikus:

```text
MongoDB
   │
   └── Cluster
         │
         └── Database
               │
               └── Collection
                     │
                     └── Document
                           │
                           └── Fields (mezők)
```

### **MongoDB cluster**

A **cluster** a MongoDB adatbázis-infrastruktúrájának egysége. A MongoDB Atlas szolgáltatásban ezen keresztül érhetjük el az adatbázisokat.

A cluster egy vagy több adatbázist tartalmazhat. A működésétől függően több szerver is részt vehet az adatok tárolásában és kezelésében.

### **MongoDB database (adatbázis)**

Az adatbázis a kapcsolódó adatok logikai csoportosítására szolgál. Egy clusteren belül több adatbázist is létrehozhatunk.

Például egy LEGO projekt esetében:

```text
Legofigures
```

Ez az adatbázis tartalmazhatja a LEGO figurák adatait tároló collectiont.

### **MongoDB collection (gyűjtemény)**

A collection dokumentumok csoportja. A relációs adatbázisok tábláihoz hasonlítható, de nem követeli meg, hogy minden dokumentum pontosan ugyanazokat a mezőket tartalmazza.

Például:

```text
Legofigures
    │
    └── legofigures
```

A `legofigures` collection a LEGO figurák adatait tartalmazza.

### **MongoDB document (dokumentum)**

A dokumentum az adatbázisban tárolt egyedi adategység. JSON-szerű, BSON formátumú, kulcs-érték párokból áll.

Például egy LEGO figura dokumentuma:

```json
{
    "_id": "674a1234567890abcdef1234",
    "magyarNev": "Rendőr",
    "angolNev": "Police Officer",
    "ar": 2500,
    "penznem": "forint",
    "kep": "rendor.jpg"
}
```

A dokumentum mezői (fields) tartalmazzák az adott LEGO figura tulajdonságait.

- **\_id:** A dokumentum egyedi azonosítója. A MongoDB automatikusan létrehozza, ha nem adunk meg saját azonosítót.
- **magyarNev:** A figura magyar neve.
- **angolNev:** A figura angol neve.
- **ar:** A figura ára.
- **penznem:** A használt pénznem.
- **kep:** A figura képének fájlneve.

### **Összefoglalás**

| MongoDB elem | Feladata                      | Relációs megfelelője        |
| ------------ | ----------------------------- | --------------------------- |
| Cluster      | Adatbázis-infrastruktúra      | Nincs közvetlen megfelelője |
| Database     | Adatok logikai csoportosítása | Adatbázis                   |
| Collection   | Dokumentumok csoportosítása   | Tábla                       |
| Document     | Egyedi adategység             | Rekord (sor)                |
| Field        | A dokumentum egy tulajdonsága | Oszlop                      |

**Fontos:** A MongoDB-ben az adatokat nem hagyományos táblákban és sorokban, hanem collection-ökben és dokumentumokban tároljuk.
