# Brew & Bloom 🌿

**Good coffee. Better moments.**

Brew & Bloom is a full-stack, interactive café website combining botanical aesthetics, cinematic animations, immersive photography and a Python-powered backend.

The project brings together modern web development, responsive design, customer authentication, interactive ordering and cloud deployment architecture to deliver a premium digital café experience.

## Live Website

[brewnbloom.lol](https://brewnbloom.lol)

## Features

### Design & Experience

- Premium dark green and cream botanical theme
- Dark mode
- Cinematic homepage photography
- Dynamic parallax scrolling
- Interactive 3D hover effects
- Animated section reveals
- Fluid transitions and micro-interactions
- Responsive desktop, tablet and mobile layouts
- Botanical motion effects
- Interactive photography galleries

### Menu & Ordering

- Categorized food and beverage menu
- Interactive product cards
- Dynamic shopping bag
- Cart quantity and subtotal calculations
- Checkout interface
- UPI QR payment workflow
- Backend order storage
- Order confirmation email integration

### Customer Accounts

- Interactive customer profile drawer
- Email OTP authentication through Resend
- Persistent browser sessions
- Verified email integration
- Login and logout functionality
- Newsletter registration

### Cloud Infrastructure

- Vercel-compatible Flask backend
- PostgreSQL and SQLite database support
- Database migration utilities
- Persistent configuration management
- Cloudflare DNS and tunnel support
- Custom domain integration
- macOS production startup scripts
- Deployment diagnostics and automated test files

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and animations |
| JavaScript | Interactive frontend functionality |
| Python | Backend development |
| Flask | Web application framework |
| SQLite | Local database storage |
| PostgreSQL | Persistent cloud database |
| Psycopg | PostgreSQL connectivity |
| Gunicorn | Production WSGI server |
| Resend | Email and OTP delivery |
| Vercel | Cloud deployment |
| Cloudflare | DNS and tunnel infrastructure |
| GitHub | Source control |

## Design Philosophy

Brew & Bloom follows a botanical editorial design philosophy, combining warm cream backgrounds, deep green accents, elegant typography and immersive café photography.

The interface emphasizes meaningful motion, intuitive navigation and a consistent visual experience across devices.

## Project Structure

```text
brewnbloom/
├── app.py
├── requirements.txt
├── vercel.json
├── .env.example
├── .gitignore
├── .vercelignore
├── README.md
├── CODEX_HANDOFF.md
├── DEPLOY_VERCEL.md
├── DEPLOY_BREWNBLOOM.md
├── DEPLOY_DEPTH_UPDATE.md
├── initialize_persistent.py
├── migrate_from_previous.py
├── migrate_sqlite_to_postgres.py
├── setup_email.py
├── start-production.command
├── run-preview.command
├── check-deployment.command
├── assets/
│   └── upi-qr.png
├── templates/
│   └── index.html
├── public/
│   └── static/
│       ├── style.css
│       ├── app.js
│       ├── account.css
│       ├── account.js
│       ├── dark-mode.css
│       ├── dark-mode.js
│       ├── hero-cinema.css
│       ├── hero-cinema.js
│       ├── botanical-energy.css
│       ├── botanical-max.css
│       ├── botanical-motion-v3.css
│       ├── atelier.css
│       ├── depth.css
│       ├── fluid-motion.css
│       ├── visible-motion.css
│       └── Images and animation assets
└── tests/
    ├── test_flow.py
    ├── test_upi.py
    └── test_vercel.py
```

## Local Installation

### Prerequisites

- Python 3
- pip
- Git

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m flask --app app run --host 127.0.0.1 --port 5058
```

### Windows

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m flask --app app run --host 127.0.0.1 --port 5058
```

Open the local development website:

http://127.0.0.1:5058

## Environment Variables

Refer to `.env.example` for configuration.

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Session signing and OTP security |
| `RESEND_API_KEY` | Resend email authentication |
| `RESEND_FROM` | Verified sender identity |
| `DATABASE_URL` | PostgreSQL connection string |

Never commit actual credentials to GitHub.

## Cloud Deployment

Brew & Bloom includes a dedicated Vercel configuration for hosting its Flask application independently of a local computer.

The cloud architecture supports:

- Vercel serverless hosting
- PostgreSQL persistent storage
- Resend email services
- Custom domain integration
- Static asset caching
- HTTP security headers

Detailed deployment instructions are available in `DEPLOY_VERCEL.md`.

## Database Management

The application supports SQLite for local development and PostgreSQL for persistent cloud storage.

Existing data can be migrated using the included `migrate_sqlite_to_postgres.py` utility.

Private configuration and local databases must remain outside the public repository.

## Testing

The repository includes test files covering:

- Application and ordering workflows
- UPI payment functionality
- Vercel deployment compatibility

Live email delivery, checkout and production deployment should be independently verified before accepting real customer orders.

## Security & Privacy

- Email-based OTP authentication
- Signed session cookies
- Environment-based credential management
- Persistent secret configuration
- HTTP security headers
- Separation of private customer data from source code

UPI QR payments require independent payment confirmation. The application is not a security-audited payment processing platform.

## Developer

**Shlok Singh**

Computer Science student and independent software developer interested in artificial intelligence, full-stack development, automation and interactive digital experiences.

[GitHub Profile](https://github.com/shloksingh121)

## Acknowledgements

Brew & Bloom was developed using AI-assisted development tools alongside human-directed design, implementation, testing and continuous refinement.

---

**Brew & Bloom — Good coffee. Better moments.**

*Where creativity, technology and coffee come together.*
