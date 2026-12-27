### **A kód magyarázata**

```javascript
await pool.query('DELETE FROM legofigurak WHERE legoId = ?', [id]);
```

A kód egy LEGO-figura rekordját törli a MySQL-adatbázis `legofigurak` táblájából.

- **DELETE FROM legofigurak:** A `legofigurak` táblából történő rekordtörlésre szolgál.
- **WHERE legoId = ?:** Meghatározza, hogy melyik LEGO-figurát szeretnénk törölni.
- **[id]\:** A tömbben átadott `id` változó tartalmazza a törlendő figura azonosítóját.
- **?:** Helyettesítő paraméter, amelynek helyére az átadott érték kerül.
- **await:** Megvárja az adatbázis-művelet befejezését.

**Fontos:** A `WHERE` feltétel elengedhetetlen, mert nélküle a `DELETE` utasítás a `legofigurak` tábla összes rekordját törölné.
