# TapCard

TapCard is a lightweight local-first web app for collecting and sharing contact details quickly on mobile.

## Run locally

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Deploy to GitHub Pages

1. In repository settings, enable **Pages** and set **Source** to **GitHub Actions**.
2. Push to `main`.
3. The workflow in `.github/workflows/deploy-pages.yml` will publish the site.

## iPhone install

1. Open the deployed URL in Safari.
2. Tap **Share**.
3. Tap **Add to Home Screen**.

## Sharing model

- **Primary:** NFC writes a URL payload where Web NFC is available (typically Android Chrome).
- **Fallback:** Native share sheet or copied link.
- **Contact export:** vCard download (`.vcf`) for easy import to contacts.

## Data model

- Contacts, profile details, and sharing preferences are persisted locally using IndexedDB.
- JSON backup export/import is available from **My Card**.
- Shared TapCard links (`#tapcard=...`) can be saved directly into the local rolodex.

All records remain local to the device browser unless the user explicitly shares them.
