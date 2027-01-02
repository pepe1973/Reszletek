Winformos alkalmazás esetén gyakran azért helyezzük a `lego_figurak.txt` forrásállományt a `bin/Debug/net9.0` mappába, mert az alkalmazás futtatásakor a program alapértelmezés szerint ebből a mappából keresi a relatív elérési úttal megadott fájlokat.

Így a fájl könnyen elérhető például a következő kóddal:

```csharp
string fajl = "lego_figurak.txt";
```

**Fontos:** Ez nem kötelező elhelyezés. A fájl más mappában is lehet, de akkor a programban megfelelő elérési utat kell megadni. A `bin` mappa tartalmát újrafordítás vagy törlés esetén a rendszer újra létrehozhatja, ezért tartós forrásállomány tárolására célszerűbb a projekt külön mappáját használni, és beállítani a fájl másolását a kimeneti könyvtárba.
