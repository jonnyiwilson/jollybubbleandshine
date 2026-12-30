# Jolly Bubble and Shine

Static business website for a Norwich cleaning service.

**Stack:** HTML · CSS · Vanilla JavaScript

## Features

- Responsive service and contact pages.
- Mobile navigation and anchor scrolling.
- Contact form with client-side validation, submission feedback and Formspree integration.
- Separate privacy, cookie and terms pages.

## Local preview

```sh
python -m http.server 8000
```

Open http://localhost:8000/ from the repository root. No package installation or build step is needed.

| File | Purpose |
| --- | --- |
| `index.html` | Main website |
| `styles.css` | Responsive design |
| `script.js` | Navigation and contact form behaviour |
| `CNAME` | Custom domain configuration |

Contact form submissions use the configured external service. Test with fictional data and confirm the intended form destination before publishing changes.
