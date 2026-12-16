# Deriv Digit Analyzer

A browser-based Deriv digit analysis dashboard. It connects directly from your browser to Deriv's WebSocket API; the app does not need a server.

## Publish the HTTPS website

GitHub Pages is configured to publish with the included `.github/workflows/pages.yml` workflow. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. A push to `main` will run the workflow; when it succeeds, open `https://derrickgithaka059-glitch.github.io/deriv-digit-analyzer/`.

## Connect to Deriv

Open the site in Chrome, enter your Deriv App ID, and optionally paste an API token with the required permissions. The token is used in your browser to authorize directly with Deriv; do not share it or paste it into source files. Start with a demo token/account. Real-money trading is risky.

The digit statistics are descriptive, not predictions or guarantees. Market outcomes are random.