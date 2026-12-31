# LinguaSign

A front-end prototype of a website for an AI sign language translation product, built with plain HTML, CSS and JavaScript.

> **Project status:** this is a UI prototype. It does **not** translate sign language yet. The demo opens your camera but shows randomly chosen gesture labels, and there is no backend or API. Product figures, pricing and API documentation on the site are placeholder content.

## Features

- Marketing pages: home, features, pricing, demo, API docs, about, blog, careers, contact and feedback
- Light and dark themes, saved between visits
- Scroll-reveal and counter animations
- Camera preview on the demo page, with simulated detection
- Client-side sign-up, login and logout
- Contact and feedback forms that save submissions to `localStorage`

## Getting started

No build step or package installation is needed.

```bash
git clone https://github.com/Abdullah-PyDev/Linguasign.git
cd Linguasign
python -m http.server 8000
```

Open <http://localhost:8000/login.html>, create an account, then log in.

Use `localhost` or HTTPS if you want to try the camera, since browsers block it on insecure origins. An internet connection is needed for assets loaded from CDNs.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html`, `home.html` | Home page |
| `features.html`, `pricing.html`, `demo.html`, `api.html` | Product pages |
| `about.html`, `blog.html`, `careers.html`, `contact.html`, `feedback.html` | Company pages |
| `login.html`, `auth.js`, `auth.css` | Sign-up and login |
| `auth-check.js` | Redirects logged-out visitors to the login page |
| `dashboard.html`, `dashboard.js`, `dashboard.css` | User dashboard |
| `script.js`, `style.css` | Shared behavior and styling |
| `.github/workflows/` | GitHub Pages deployment |

## Security notice

The login system is for demonstration only. It runs entirely in the browser, so anyone can bypass it, and credentials in the source code are public. Do not enter a password you use elsewhere. Real authentication must be handled by a server.

## Known limitations

- Sign-to-text and text-to-sign are not implemented.
- Accounts and form submissions stay in one browser and are never sent anywhere.
- Logging out from most pages deletes all locally registered accounts.

## Deployment

Pushes to `main` run the GitHub Pages workflow. The site can also be served by any static host.

## Roadmap

- [ ] Real sign recognition from the camera feed
- [ ] Sign language output for typed text
- [ ] Server-side authentication
- [ ] Backend for contact and feedback forms

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE) © 2025 Abdullah Shafiq
