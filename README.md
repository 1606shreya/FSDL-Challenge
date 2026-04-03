# Social Links Profile

This is a simple static site showcasing a social‑links profile card with a premium glassmorphism design.

## Project structure
```
social-links-profile-main/
├─ index.html          # Main HTML page (premium design)
├─ style.css           # Glassmorphism CSS
├─ server.js           # Express server (serves static files)
├─ package.json        # npm package (express dependency)
├─ assets/             # Images (avatar, favicon)
└─ design/             # Design mockups (optional)
```

## Prerequisites
- **Node.js** (v24 or later) and **npm** installed.
- No other global dependencies are required.

## Setup & run (local development)
```bash
# 1. Navigate into the project folder
cd "C:/Users/Admin/Downloads/social-links-profile-main/social-links-profile-main"

# 2. Install dependencies
npm install

# 3. Start the development server (listens on http://localhost:8080)
npm run dev
```
The server will output something like:
```
Server is running at http://localhost:8080
```
Open that URL in your browser to view the site.

## Changing the port
The server uses port **8080** by default. To use a different port, set the `PORT` environment variable before running:
```bash
PORT=5000 npm run dev   # runs on http://localhost:5000
```

## Production build (optional)
Since this is a static site, you can serve the files with any static web server (Nginx, Apache, Netlify, Vercel, etc.) by copying the contents of the folder.

---
**Note:** The outer folder `C:/Users/Admin/Downloads/social-links-profile-main` only contains this inner project folder. All commands must be run from the inner directory shown above.
