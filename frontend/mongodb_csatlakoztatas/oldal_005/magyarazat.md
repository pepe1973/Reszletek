### **A kód magyarázata**

```js
try {
} catch (error) {
    console.error(`Adatbáziscsatlakozás hiba: ${error.message}`);
}
```

- A `try` blokkban helyezzük el azt a kódot, amelynek végrehajtása során hiba keletkezhet.
- A `catch` blokk akkor hajtódik végre, ha a `try` blokkban hiba történik.
- Az `error` változó tartalmazza a bekövetkezett hiba adatait.
- Az `error.message` a hiba szöveges leírását tartalmazza.
- A `console.error()` segítségével hibaüzenetet írunk a konzolra.

### **Mi az a try/catch szerkezet?**

A `try/catch` egy JavaScriptben használható hibakezelési szerkezet.

Segítségével elkerülhetjük, hogy egy programban bekövetkező hiba ellenőrizetlenül megszakítsa a végrehajtást. A `try` blokkban figyeljük a hibalehetőségeket, a `catch` blokkban pedig kezeljük a bekövetkezett hibákat.

**Röviden:** a `try/catch` segítségével felismerhetjük és kezelhetjük a program futása közben bekövetkező hibákat.
