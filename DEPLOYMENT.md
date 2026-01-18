# Deployment Guide

## Brand Hub (index.html)

The Remote Integrity Brand Hub is deployed on Railway as a static site.

### Current Setup

- **File**: `index.html`
- **Platform**: Railway
- **Type**: Static HTML/CSS/JavaScript

### Deployment Process

1. Push changes to your repository
2. Railway automatically detects and deploys the `index.html` file
3. The site is served as a static site

### Local Development

To preview the brand hub locally:

```bash
# Option 1: Using Python's built-in server
python3 -m http.server 8000

# Option 2: Using Node.js http-server (if installed)
npx http-server -p 8000

# Option 3: Using PHP's built-in server
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

### Future Improvements

Consider adding:
- A simple Node.js/Express server for better routing and future API integration
- Environment variables for configuration
- Build process if you add TypeScript/React/etc.
- CI/CD pipeline for automated deployments

### Railway Configuration

If you need to customize Railway deployment, you can create a `railway.json` or `railway.toml` file. For a static site, Railway should auto-detect and serve the HTML file without additional configuration.
