## A React + Vite projekt könyvtárstruktúrája

```text
Lego_frontend/
│
├── node_modules/
│
├── public/
│   ├── images/
│   └── lego-logo.jpg
│
├── src/
│   ├── assets/
│   ├── components/
│   │   └── Navbar/
│   │
│   ├── pages/
│   │   ├── Home_oldal/
│   │   └── LegoFigures_oldal/
│   │
│   ├── App.css
│   ├── App.jsx
│   └── main.jsx
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── README.md
└── vite.config.js
```

### Rövid magyarázat:

1. node_modules/

A projekt által telepített npm csomagokat és azok függőségeit tartalmazza. Automatikusan jön létre az npm csomagok telepítésekor.

2. public/

A nyilvánosan elérhető statikus fájlok helye. Itt találhatók például a képek és a projekt logója.

3. src/

A React alkalmazás forráskódját tartalmazza.

- assets/: Képek, ikonok és egyéb statikus erőforrások.
- components/: Újrafelhasználható React-komponensek, például a navigációs sáv.
- pages/: Az alkalmazás oldalait megvalósító komponensek.
- App.css: Az alkalmazás stílusbeállításai.
- App.jsx: Az alkalmazás fő komponense.
- main.jsx: A React alkalmazás belépési pontja, innen indul a felület megjelenítése.

4. Fontos konfigurációs fájlok

- package.json: A projekt adatai, függőségei és futtatási parancsai.
- package-lock.json: A telepített csomagok pontos verzióit rögzíti.
- vite.config.js: A Vite konfigurációs beállításai.
- eslint.config.js: A kódellenőrzés beállításai.
- .gitignore: Meghatározza, mely fájlokat és mappákat hagyja figyelmen kívül a Git.
- index.html: A webalkalmazás alap HTML-fájlja.
- README.md: A projekt leírása.
  Összefoglalás
  A könyvtárstruktúra jól elkülöníti az alkalmazás különböző részeit. A src mappában található a React alkalmazás forráskódja, a public mappában a statikus fájlok, míg a projekt gyökérkönyvtárában a működéshez és fejlesztéshez szükséges konfigurációs fájlok helyezkednek el.
