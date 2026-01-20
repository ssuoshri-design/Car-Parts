# Deployment Guide: ProParts USA

Your application is a **Vite + React Single Page Application (SPA)**. It is highly optimized and can be hosted on any static site hosting provider.

## Prerequisite: Build the App
Before deploying, you must generate the production files. I have already run this, but for reference:
```bash
npm run build
```
This creates a `dist/` folder containing your HTML, CSS, and JavaScript. This `dist` folder is what you will upload.

---

## Option 1: Netlify (Recommended - Easiest)
Netlify is perfect for this type of app.

1.  **Create an Account**: Go to [netlify.com](https://www.netlify.com) and sign up.
2.  **Drag & Drop**:
    - Log in to your Netlify dashboard.
    - Locate the `dist` folder in your project directory: `/Users/apple/Desktop/Car Parts Website/dist`
    - Drag the **entire `dist` folder** onto the Netlify "Sites" area.
3.  **Domain Setup**:
    - Once uploaded, Netlify gives you a random URL (e.g., `fast-cars-123.netlify.app`).
    - Go to **Site Settings > Domain Management**.
    - Click **Add Custom Domain** and enter your domain (e.g., `propartsusa.com`).
    - Follow the DNS instructions (usually adding an A record or CNAME).

---

## Option 2: Vercel (Industry Standard)
Used by companies like Uber and Adobe.

1.  **Install CLI**:
    ```bash
    npm i -g vercel
    ```
2.  **Deploy**:
    Run this command in your project terminal:
    ```bash
    vercel
    ```
3.  **Follow Prompts**:
    - Set up and deploy? **Y**
    - Which scope? (Select your user)
    - Link to existing project? **N**
    - Project Name: `proparts-usa`
    - Directory? `./`
4.  **Domain**: Vercel will guide you to map your domain in their dashboard.

---

## Option 3: Traditional Hosting (cPanel / Apache / Nginx)
If you have a GoDaddy or Bluehost shared hosting plan:

1.  **Build**: Run `npm run build`.
2.  **Upload**:
    - Use an FTP client (like FileZilla) or your host's File Manager.
    - Upload the **contents** of the `dist/` folder to your `public_html` directory.
3.  **Fix Routing** (Crucial!):
    - React apps handle routing internally (`/orders`, `/shop`).
    - If you refresh a page on traditional hosting, you might get a 404.
    - **Fix**: Create a `.htaccess` file in `public_html` with this content:
    ```apache
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteBase /
      RewriteRule ^index\.html$ - [L]
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteRule . /index.html [L]
    </IfModule>
    ```

---

## Final Verification Checklist
- [ ] **SSL Certificate**: Ensure your host enables HTTPS (Netlify/Vercel do this auto).
- [ ] **Routing**: Test refreshing the page on a sub-route (e.g., go to `/orders` and hit refresh).
- [ ] **Environment**: Since we use mock data, no backend configuration is needed yet.
