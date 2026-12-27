```bash
// Indítsuk el a szervert
npm run dev
```

```http
// rest.http
Send Request
POST http://localhost:3600/api/new-figure HTTP/1.1
Content-Type: application/json

{
    "magyarNev": "Newt Scamander - Sötétnarancs mellény",
    "angolNev": "Newt Scamander - Dark Orange Vest",
    "ar": 7990,
    "magyarMegjegyzes": "Utolsó darabok!",
    "angolMegjegyzes": "Last pieces!",
    "penznem": "forint",
    "kep": "newt-scamander.jpg"
}
```
