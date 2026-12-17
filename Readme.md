cat << 'EOF' > README.md
# Basic DNS Setup

A practical step-by-step tutorial and lab demonstrating how DNS records work, how to publish a site on **GitHub Pages** (`*.github.io`), and how to configure domain routing on a **Linux / Nginx Server**.

- **Project URL:** https://roadmap.sh/projects/basic-dns-setup
- **GitHub Repository:** https://github.com/sehar-ali-dev/Basic-DNS-Setup
- **Live GitHub Pages Subdomain:** https://sehar-ali-dev.github.io/Basic-DNS-Setup/

---

## 1. DNS Fundamentals & Record Types

| Record Type | Purpose | Example |
| :--- | :--- | :--- |
| **A** | Maps a domain or subdomain to an **IPv4 address** | `sehar-dns.local` → `127.0.0.1` |
| **AAAA** | Maps a domain or subdomain to an **IPv6 address** | `example.com` → `2001:db8::1` |
| **CNAME** | Points an alias/subdomain to **another domain name** | `www.example.com` → `sehar-ali-dev.github.io` |
| **TXT** | Stores verification and email security records | `"v=spf1 ..."` |

---

## 2. Task #1 — GitHub Pages Hosting & Custom Domain Setup

### Step A: Get Free GitHub Pages Subdomain (`*.github.io`)
1. Push `index.html`, CSS, JS, and `README.md` to a public GitHub repository (`Basic-DNS-Setup`).
2. Open the repository on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. GitHub automatically publishes the live site at:
   `https://sehar-ali-dev.github.io/Basic-DNS-Setup/`

### Step B: Pointing a Custom Domain to GitHub Pages
When attaching a custom domain in a DNS provider (Cloudflare, Namecheap, GoDaddy):
* **Subdomain (`www`):** Add a `CNAME` record pointing `www` → `sehar-ali-dev.github.io`.
* **Apex / Root Domain (`@`):** Add `A` records pointing `@` to GitHub Pages IPv4 addresses.
* **GitHub Settings:** Enter the domain under **Settings → Pages → Custom domain**, save, and enable **Enforce HTTPS**.

---

## 3. Task #2 — Linux Server / Droplet DNS & Nginx Setup

### Step A: DNS `A` Record Configuration
In a DNS dashboard (or `/etc/hosts` for local WSL lab testing), map the domain/subdomain to the server IP:
* **Type:** `A`
* **Host:** `@` or `dns-lab`
* **Value:** `<SERVER_IP>` (or `127.0.0.1` for local lab testing)

### Step B: Nginx Virtual Host (`server_name`)
```nginx
server {
    listen 80;
    listen [::]:80;

    server_name sehar-dns.local;
    root /var/www/basic-dns-setup;
    index index.html;

    location / {
        try_files $uri$uri/ =404;
    }
}