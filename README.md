<p align="center">
  <img src="assets/readme/hero.svg" alt="LinkedIn Article Generator — Express &amp; Puppeteer Automation" width="100%" />
</p>

<p align="center">
  <strong>Node.js Express webhook and Puppeteer automation service for publishing posts to LinkedIn.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white" alt="Node.js + Express" />
  <img src="https://img.shields.io/badge/Puppeteer-Automation-40B5A4?logo=puppeteer&logoColor=white" alt="Puppeteer" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/Linkedin-Article-Generator" alt="Last Commit" />
</p>

---

## Overview

**Linkedin-Article-Generator** exposes an Express HTTP endpoint (`POST /post-to-linkedin` in `server.js`) and standalone script (`post-linkedin.js`) that launch headless Chromium via **Puppeteer**, load session cookies, navigate to the LinkedIn feed, and publish text posts programmatically.

## Features

- **API-Key-Protected Endpoint (`server.js`)**: Validates `x-api-key` against `process.env.API_KEY` before triggering a post.
- **Session Cookie Reuse**: Loads local `cookies.json` to avoid repeated logins and handles LinkedIn's "Welcome Back" prompt.
- **Automated Feed Composer**: Locates LinkedIn's post-creation modal selectors and publishes `req.body.text`.

## Tech Stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express 5, `body-parser`, `dotenv` |
| Browser Automation | `puppeteer`, `puppeteer-core`, `chrome-aws-lambda` |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/Linkedin-Article-Generator.git
cd Linkedin-Article-Generator
npm install
```

Configure a local `.env` file (never commit `.env` or `cookies.json`):

```env
API_KEY=your_webhook_secret
```

Start the server:

```bash
npm start
```

Send a post request:

```bash
curl -X POST http://localhost:3000/post-to-linkedin \
  -H "Content-Type: application/json" \
  -H "x-api-key: your_webhook_secret" \
  -d '{"text": "Hello from automated LinkedIn poster!"}'
```

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── server.js            # Express API & Puppeteer LinkedIn poster
├── post-linkedin.js     # Standalone posting script
└── package.json         # Dependencies & start script
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
