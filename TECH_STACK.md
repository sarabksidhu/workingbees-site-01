# WorkingBees Global — Tech Stack & Environment Setup

## What This Project Is

A fully self-contained single-page website for WorkingBees Global (IT & Non-IT
Recruitment Agency), served via a lightweight Node.js/Express server.
No database, no build step, no framework — just one HTML file served statically.

---

## Tech Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Frontend** | HTML5 / CSS3 / Vanilla JS | — | Single-page website |
| **Fonts** | Playfair Display | via Google Fonts CDN | Display/heading font |
| **Fonts** | Satoshi | via Fontshare CDN | Body/UI font |
| **Icons** | Lucide Icons | 0.x (latest) via unpkg CDN | UI icons |
| **Server** | Node.js | 18.x or 20.x (LTS) | JavaScript runtime |
| **Framework** | Express.js | 4.18.x | HTTP server / static file serving |
| **Process Manager** | PM2 | 5.x | Keep server alive 24/7, auto-restart |
| **Reverse Proxy** | Nginx | 1.18+ | Domain routing, HTTPS termination |
| **SSL** | Let's Encrypt + Certbot | latest | Free HTTPS certificate |
| **Version Control** | Git | 2.x | Source control |
| **Hosting** | Any VPS or Netlify/Vercel | — | Deployment target |

---

## What You Need to Download / Install

### 1. Node.js (JavaScript Runtime) — REQUIRED
The core runtime that runs the server.

- **Download:** https://nodejs.org/en/download
- **Version:** 18 LTS or 20 LTS (either works)
- **Verify install:**
  ```bash
  node -v     # should show v18.x.x or v20.x.x
  npm -v      # should show 9.x or 10.x
  ```

> On Ubuntu/Debian server:
> ```bash
> curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
> sudo apt install -y nodejs
> ```

---

### 2. Git — REQUIRED
To clone this repo from GitHub onto your server.

- **Download:** https://git-scm.com/downloads
- **Verify install:**
  ```bash
  git --version    # should show git version 2.x.x
  ```

> On Ubuntu/Debian server:
> ```bash
> sudo apt install -y git
> ```

---

### 3. PM2 (Process Manager) — REQUIRED for VPS hosting
Keeps the Node.js server running 24/7 and restarts it on crashes or reboots.

- **Install after Node.js is ready:**
  ```bash
  npm install -g pm2
  pm2 --version    # confirm install
  ```

---

### 4. Nginx (Reverse Proxy) — REQUIRED for VPS hosting
Routes traffic from port 80/443 (your domain) to the Node.js app on port 3000.

> On Ubuntu/Debian server:
> ```bash
> sudo apt install -y nginx
> nginx -v    # confirm install
> ```

---

### 5. Certbot / Let's Encrypt (Free SSL) — REQUIRED for HTTPS
Issues a free SSL certificate so your site runs on `https://`.

> On Ubuntu/Debian server:
> ```bash
> sudo apt install -y certbot python3-certbot-nginx
> ```

---

### 6. npm Packages (Auto-installed via `npm install`)
These are listed in `package.json` and installed automatically — you don't
need to download them manually.

| Package | Version | Purpose |
|---------|---------|---------|
| `express` | ^4.18.2 | HTTP server framework |
| `nodemon` | ^3.0.1 | Dev only — auto-restarts server on file change |

---

## Local Development Setup (Your Laptop)

### Prerequisites
- Node.js 18 or 20 installed
- Git installed

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/workingbees-site.git
cd workingbees-site

# 2. Install dependencies
npm install

# 3. Run in development mode (auto-restarts on changes)
npm run dev

# 4. Open in browser
# → http://localhost:3000
```

---

## Production Server Setup (VPS)

### Prerequisites on the server
- Ubuntu 20.04 / 22.04 (recommended)
- Node.js 20 LTS
- Git
- PM2
- Nginx
- Certbot

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/workingbees-site.git /var/www/workingbees
cd /var/www/workingbees

# 2. Install dependencies
npm install --omit=dev

# 3. Start with PM2
pm2 start ecosystem.config.js
pm2 save
pm2 startup   # run the printed command to enable auto-start on reboot

# 4. Set up Nginx
sudo cp nginx.conf /etc/nginx/sites-available/workingbees
sudo ln -s /etc/nginx/sites-available/workingbees /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# 5. Get free SSL certificate
sudo certbot --nginx -d workingbees.net -d www.workingbees.net

# 6. Done — site is live at https://workingbees.net
```

---

## Deploying Updates (After a Code Change)

```bash
cd /var/www/workingbees

# Pull latest from GitHub
git pull origin main

# Restart the server
pm2 restart workingbees
```

That's it — your site updates in seconds.

---

## Recommended Free Hosting Alternatives (No VPS needed)

If you don't want to manage a server, deploy directly from GitHub for free:

| Platform | How to deploy | Free tier |
|----------|--------------|-----------|
| **Netlify** | Connect GitHub repo → auto-deploys on every push | ✅ Free |
| **Vercel** | Connect GitHub repo → auto-deploys on every push | ✅ Free |
| **GitHub Pages** | Enable in repo Settings → Pages | ✅ Free |
| **Render** | Connect GitHub repo, select "Static Site" | ✅ Free |

For these platforms, just use the `public/index.html` file — no Node.js needed.

---

## Future: Adding Claude AI (Optional)

If you want to add AI features (chatbot, CV screener, job matcher):

1. Sign up at https://console.anthropic.com
2. Create an API key
3. Install the SDK: `npm install @anthropic-ai/sdk`
4. Store your key safely: add `ANTHROPIC_API_KEY=sk-ant-...` to a `.env` file
5. Install dotenv: `npm install dotenv`

Never commit your API key to GitHub — add `.env` to `.gitignore` (already done).

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `PORT` | Optional | Port to run the server on (default: `3000`) |
| `NODE_ENV` | Optional | Set to `production` on server |
| `ANTHROPIC_API_KEY` | Optional | Only needed if adding Claude AI features |

Create a `.env` file in the root for local development:
```
PORT=3000
NODE_ENV=development
# ANTHROPIC_API_KEY=sk-ant-your-key-here
```
