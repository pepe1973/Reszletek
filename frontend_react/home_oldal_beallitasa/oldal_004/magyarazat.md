### **A kód magyarázata**

```jsx
<h1>Üdvözlünk az oldalunkon!</h1>
<div className="home-lego-figures">
    <div className="home-lego-figure">
        <img
            src={albus}
            alt="kep"
        />
        <p>Albus Dumbledore</p>
    </div>
    <div className="home-lego-figure">
        <img
            src={molly}
            alt="kep"
        />
        <p>Molly Weasley</p>
    </div>
</div>
```

- A `<h1>` egy első szintű címsor, amely az oldal üdvözlő szövegét jeleníti meg.
- A `home-lego-figures` osztályú `div` tárolja a LEGO figurák megjelenítéséhez szükséges elemeket.
- A `home-lego-figure` osztályú belső `div` egy-egy figura adatait fogja össze.
- Az `<img>` elem jeleníti meg a képeket. A `src` attribútum a korábban importált képekre hivatkozik.
- Az `alt` attribútum alternatív szöveget ad a képhez, amely akkor is hasznos, ha a kép nem töltődik be.
- A `<p>` bekezdésben jelenik meg az adott LEGO figura neve.

A CSS-osztályok segítségével külön-külön szabályozható a figurák és a képek megjelenése, például az elrendezésük és a méretük.
