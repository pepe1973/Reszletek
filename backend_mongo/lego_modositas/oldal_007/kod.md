```bash
// Indítsuk el a szervert
npm run dev
```

```http
// rest.http
Send Request
PUT http://localhost:3600/api/figure-update/6b1e4a8eef7c1a9f9a3a0724 HTTP/1.1
Content-Type: application/json

{
    "magyarNev": "Molly Weasley",
	"angolNev": "Molly Weasley",
	"ar": 7990,
	"magyarMegjegyzes": "Elfogyott!",
	"angolMegjegyzes": "Sold out!",
	"penznem": "forint",
	"kep": "molly-weasley.jpg"
}
```
