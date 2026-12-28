### **A kód magyarázata**

```jsx
<div className="figures-kontener">
    {legoFigures.map((figure) => (
        <div
            key={figure._id}
            className="lego-figure-kontener">
            <h3>{figure.magyarNev}</h3>
            {penznem === 'forint' ? <p>Ár: {figure.ar} Ft</p> : <p>Ár: {(figure.ar / 377).toFixed(2)} &euro;</p>}
            <div className="kep-kontener">
                <img
                    src={`/images/${figure.kep}`}
                    alt={figure.magyarNev}
                />
            </div>
            <p>{figure.magyarMegjegyzes}</p>
        </div>
    ))}
</div>
```

- A `figures-kontener` osztályú `<div>` tartalmazza a LEGO figurák listáját.
- A `legoFigures.map()` végigiterál a figurák tömbjén, és minden elemhez létrehoz egy megjelenítő elemet.
- A `key={figure._id}` egyedi azonosítót rendel az egyes elemekhez, amely segíti a Reactet a lista kezelésében.
- A `figure.magyarNev` megjeleníti a figura magyar nevét.
- A ternáris operátor a kiválasztott pénznem alapján jeleníti meg az árat:
    - Forint esetén az eredeti árat és az Ft jelölést.
    - Euró esetén a 377-tel osztott, két tizedesjegyre kerekített értéket.
- Az `<img>` elem megjeleníti a figura képét az `images` mappából.
- Az `alt` attribútum alternatív szövegként a figura nevét tartalmazza.
- A `figure.magyarMegjegyzes` megjeleníti a figurához tartozó magyar megjegyzést.
