# True Guard Insurance Agency

A static marketing website for True Guard Insurance Agency, an independent insurance agency located at **17996 FM 529, Houston, TX 77095**.

## Pages

- `index.html` — Home / overview
- `about.html` — Agency story and team
- `services.html` — Auto, Home, Life, Commercial, and Specialty insurance
- `quote.html` — Free quote request form
- `contact.html` — Address, hours, embedded map, and contact form

## Structure

```
.
├── index.html
├── about.html
├── services.html
├── quote.html
├── contact.html
├── css/
│   └── styles.css
└── js/
    └── main.js
```

## Running locally

No build step required — just open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Notes

- The quote and contact forms are handled client-side (success confirmation only). To actually receive submissions, wire the forms to a backend endpoint, Formspree, Netlify Forms, or a similar service.
- The phone numbers and email are placeholders — update the footer, top bar, and contact page with the real values when ready.
- The map uses a public Google Maps embed for the office address; swap in an API key / custom style if desired.
