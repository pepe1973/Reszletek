### **A kód magyarázata**

```js
{
    magyarNev: String,
    angolNev: String,
    ar: Number,
    magyarMegjegyzes: String,
    angolMegjegyzes: String,
    penznem: String,
    kep: String,
},
{ timestamps: true },
```

Az első objektum meghatározza a LEGO-figura dokumentumának mezőit és azok adattípusait.

- `magyarNev`: a figura magyar neve (`String`).
- `angolNev`: a figura angol neve (`String`).
- `ar`: a figura ára (`Number`).
- `magyarMegjegyzes`: magyar nyelvű megjegyzés (`String`).
- `angolMegjegyzes`: angol nyelvű megjegyzés (`String`).
- `penznem`: a pénznem megnevezése (`String`).
- `kep`: a kép fájlneve (`String`).

A második objektum a séma beállításait tartalmazza. A `timestamps: true` automatikusan kezeli a dokumentum létrehozásának és módosításának időpontját.

### **A timestamps beállítás**

A Mongoose `timestamps: true` beállítása két automatikus mezőt hoz létre:

- `createdAt`: a dokumentum létrehozásának időpontja.
- `updatedAt`: a dokumentum utolsó módosításának időpontja.

**Példa:**

```js
{
    magyarNev: "Rendőr",
    angolNev: "Police Officer",
    ar: 2500,
    createdAt: "2026-12-12T10:00:00.000Z",
    updatedAt: "2026-12-12T10:00:00.000Z"
}
```

Új dokumentum mentésekor mindkét mező automatikusan megkapja az aktuális időpontot. Módosításkor a Mongoose frissíti az `updatedAt` értékét.

Ezeket a mezőket nem szükséges kézzel létrehozni vagy frissíteni.
