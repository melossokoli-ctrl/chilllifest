# ChilliFestë — melos

Faqja zyrtare e **ChilliFestë** (Hot Edition · 7–9 Gusht 2026 · Krushë e Madhe).

## Si ta hapësh faqen

**Mos e hap `index.html` me dyklikim** — nuk funksionon sepse projekti është React + Vite (duhet server).

### Më e lehta (Windows)

Dykliko **`HAP-FAQEN.bat`** në këtë folder. Hap automatikisht shfletuesin në `http://localhost:5173`.

### Me terminal

```bash
npm install
npm run dev
```

Hap [http://localhost:5173](http://localhost:5173).

## Build për prodhim

```bash
npm run build
npm run preview
```

Skedarët statikë në `dist/` — ngarko në çdo host (Netlify, Vercel, etj.).

## Faqe private

- **Fjalëkalim:** vendoset në skedarin `.env` → `VITE_SITE_PASSWORD=...`
- Parazgjedhja lokale: `chillifeste2026` (ndryshoje në `.env` para publikimit)
- **Google:** `noindex` + `robots.txt` bllokon indeksimin
- **Rrjeti:** serveri dev/preview dëgjon vetëm në `127.0.0.1` (jo në Wi‑Fi)

Për ta çaktivizuar fjalëkalimin, fshi rreshtin `VITE_SITE_PASSWORD` nga `.env`.
