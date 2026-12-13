### **A kód magyarázata**

```js
console.log('Sikeres adatbáziscsatlakozás!');

app.listen(PORT, () => {
    console.log(`http://localhost:${PORT}/api`);
});
```

- `console.log()`: kiírja a konzolra, hogy az adatbázis-kapcsolat sikeresen létrejött.
- `app.listen(PORT, ...)`: elindítja az Express szervert a `PORT` változóban megadott porton.
- `() => { ... }`: egy callback függvény, amely a szerver sikeres elindulása után fut le.
- `http://localhost:${PORT}/api`: kiírja a szerver elérési címét.

### **Az app.listen() függvény**

Az Express `listen()` metódusa elindítja a webszervert, és figyelni kezdi a megadott porton érkező HTTP-kéréseket.

**Általános szintaxisa:**

```js
app.listen(port, callback);
```

- `port`: a portszám, amelyen a szerver fogadja a kéréseket.
- `callback`: egy opcionális függvény, amely a szerver elindulása után hajtódik végre.

**Példa:**

```js
app.listen(3600, () => {
    console.log('A szerver elindult!');
});
```

Ebben az esetben a szerver a 3600-as porton lesz elérhető, például a `http://localhost:3600/api` címen.
