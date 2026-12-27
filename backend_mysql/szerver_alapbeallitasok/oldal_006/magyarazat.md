### **A kód magyarázata**

```text
node_modules
.env
rest.http
```

A felsorolt bejegyzések meghatározzák, hogy a Git verziókezelő rendszer mely állományokat és mappákat hagyja figyelmen kívül. Ezek nem kerülnek be a Git által követett állományok közé, ha korábban még nem adtuk hozzá őket.

### **A .gitignore állomány**

A `.gitignore` állomány célja, hogy meghatározza, mely projektállományokat és mappákat ne kezelje a Git verziókezelő rendszer.

- **node_modules:** A telepített npm csomagokat tartalmazó mappa. Nem szükséges feltölteni, mert a csomagok a `package.json` és a `package-lock.json` alapján újratelepíthetők.
- **.env:** Környezeti változókat és gyakran bizalmas adatokat, például adatbázis-kapcsolati adatokat tartalmaz. Ezeket nem célszerű feltölteni egy nyilvános Git-tárolóba.
- **rest.http:** A backend HTTP-kéréseinek tesztelésére szolgáló állomány. Ebben az esetben a Git nem követi az állomány változásait.

**Fontos:** A `.gitignore` csak azokat az állományokat hagyja figyelmen kívül, amelyeket a Git korábban még nem kezdett el követni. Ha egy állományt már hozzáadtunk a verziókezeléshez, a `.gitignore` önmagában nem távolítja el onnan.
