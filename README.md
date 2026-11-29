# GameStudioSite

Full-stack website for JZB4 Studios, rebuilt from WordPress (Astra + Elementor)
as a custom ASP.NET Core MVC application on .NET 10.

Live: https://jzb4.com

<img width="1852" height="867" alt="Screenshot 2026-11-29 174403" src="https://github.com/user-attachments/assets/40bd1500-17ff-4346-a309-8185c35cc9d9" alt="jzb4.com home page" />
<img width="1860" height="863" alt="Screenshot 2026-11-29 174429" src="https://github.com/user-attachments/assets/6ef266d4-903b-4e2c-843a-a96b6eb71b7b" alt="Admin dashboard"/>

## Features
- Responsive studio site: Home, Games, Services, About, Updates, Contact
- Custom admin panel with authentication and CRUD for games and updates
- Rich-text editor (Quill 2) with images, tables and embedded media
- Image upload pipeline: validation, resizing, compression, responsive variants
- Contact form with email delivery, bot protection and input validation
- Search across articles, games, services and static pages
- SEO: canonical URLs, metadata, Open Graph tags, sitemap, robots.txt
- Automated Docker builds and CI/CD deployment with GitHub Actions
- Cloudflare for DNS, HTTPS, caching, security and ingress

## Tech
| Area | Technology |
|---|---|
| Backend | C#, ASP.NET Core MVC, .NET 10, Razor |
| Data | MongoDB Atlas (site content); SQLite + ASP.NET Core Identity (admin auth) |
| Frontend | HTML, CSS, JavaScript, Bootstrap, jQuery, Quill 2 |
| Email, security | MailKit with Zoho SMTP; Cloudflare Turnstile |
| Images | SixLabors ImageSharp |
| Deployment | Docker, GitHub Actions, GitHub Container Registry, Google Cloud VM, Cloudflare Tunnel |

## Architecture
Browser -> Cloudflare -> Cloudflare Tunnel -> Docker container on a Google Cloud
VM. Content is stored in MongoDB Atlas; admin accounts in SQLite.

## Run locally
1. Install Docker (or the .NET 10 SDK) and have a MongoDB connection ready
   (an Atlas free-tier cluster or a local MongoDB).
2. Copy `.env.example` to `.env` and fill in your values.
3. Run `docker compose up --build`; the site is at http://localhost:8080.
4. Log in to the admin panel with the account you set in `AdminAccount__*`.

## Configuration
Settings are read from `.env` (never committed); `.env.example` lists every variable.

| Variable | Purpose |
|---|---|
| `MongoDB__ConnectionString`, `MongoDB__DatabaseName` | MongoDB Atlas or local instance for site content |
| `Smtp__Host`, `Smtp__Port`, `Smtp__Username`, `Smtp__Password` | SMTP server login (Zoho in production) |
| `Smtp__FromAddress`, `Smtp__FromName`, `Smtp__ToAddress` | Sender and recipient for contact-form emails |
| `Turnstile__SiteKey`, `Turnstile__SecretKey` | Cloudflare Turnstile bot protection (Cloudflare provides test keys for local use) |
| `AdminAccount__Email`, `AdminAccount__Password` | Admin account created for the admin panel; choose a strong password |

## CI/CD
- Every push and pull request: restore, build (.NET 10), build the Docker image.
- On push to `main`: the image is pushed to GitHub Container Registry
  (`latest` and the commit SHA) and the deploy job connects to the Google Cloud
  VM over SSH through Cloudflare Access, then runs `docker compose pull`,
  `docker compose up -d` and prunes old images.
- All credentials are GitHub Actions secrets.
