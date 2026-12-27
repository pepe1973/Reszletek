### **A cím és a logó magyarázata**

```html
<link
    rel="icon"
    type="image/svg+xml"
    href="/lego-logo.jpg" />

<title>Lego figurák</title>
```

- `<title>Lego figurák</title>`**:** Meghatározza a weboldal címét, amely a böngésző lapfülén jelenik meg.
- `<link rel="icon">`**:** Beállítja a weboldalhoz tartozó ikont (favicon), amely szintén a böngésző lapfülén látható.
- `type="image/svg+xml"`**:** Megadja az ikon MIME-típusát. Mivel a megadott fájl `.jpg` kiterjesztésű, helyesen `image/jpeg` értéket kell használni.
- `href="/lego-logo.jpg"`**:** Megadja a logó elérési útvonalát. A kezdő `/` azt jelenti, hogy a fájlt a `public` mappából keresi a Vite.

**Helyes változat:**

```html
<link
    rel="icon"
    type="image/jpeg"
    href="/lego-logo.jpg" />

<title>Lego figurák</title>
```

Így a „Lego figurák” szöveg jelenik meg a böngésző lapfülén címként, a LEGO-logó pedig a lapfül ikonjaként.
