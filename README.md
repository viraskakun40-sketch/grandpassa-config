# GrandPassa content

Public JSON pack for the GrandPassa iPhone app.

Raw URL:

https://raw.githubusercontent.com/viraskakun40-sketch/grandpassa-config/main/grandpassa-content.json

Edit `grandpassa-content.json` and commit to update quizzes, chronicles, facts, legends, glossary, banners, disabled themes, and the first-run landing without a new App Store build. Photos stay inside the app binary.

Landing fields:

- `showLanding` — show the first-run screen (`true` / `false`)
- `landingURL` — HTTPS page opened from the landing (Privacy Policy by default)
- `landingHeadline` / `landingBody` — `{ "tr": "...", "en": "..." }`
