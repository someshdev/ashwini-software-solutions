# Ashwini Software Solutions

Official website for **Ashwini Software Solutions** — a software company offering custom development, SaaS/web apps, mobile apps, API integrations, IT consulting, and maintenance services for individuals, groups, and businesses.

🌐 **Live site:** [your-username.github.io/ashwini-software-solutions](https://your-username.github.io/ashwini-software-solutions)

---

## About

Ashwini Software Solutions builds reliable, scalable, and innovative software tailored to the unique needs of each client — from solo entrepreneurs to large enterprises.

---

## Features

- Responsive design (mobile, tablet, desktop)
- Sticky navigation with smooth scrolling
- Services, Why Us, Process, Testimonials, and Contact sections
- Working contact form with success feedback
- Deployed via GitHub Pages with free HTTPS

---

## Tech Stack

- HTML5
- CSS3 (no frameworks)
- Vanilla JavaScript

---

## Project Structure

```
ashwini-software-solutions/
├── index.html       # Main website file
├── CNAME            # Custom domain (add when ready)
└── README.md        # This file
```

---

## Local Development

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/ashwini-software-solutions.git
cd ashwini-software-solutions

# Open in browser
open index.html
```

No build steps or dependencies required — it's plain HTML/CSS/JS.

---

## Deployment

This site is deployed via **GitHub Pages**.

To update the site:

```bash
git add .
git commit -m "Your update message"
git push
```

GitHub Pages will automatically redeploy within a few seconds.

---

## Custom Domain Setup

To connect a custom domain (e.g. `ashwinisoft.in`):

1. Create a `CNAME` file with your domain name inside
2. Push it to GitHub
3. Add these DNS A records at your domain registrar:

| Type  | Host | Value           |
|-------|------|-----------------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | YOUR_USERNAME.github.io |

4. In GitHub → Settings → Pages → enter your custom domain → enable **Enforce HTTPS**

---

## Contact

For inquiries: hello@ashwinisoft.com

---

© 2026 Ashwini Software Solutions. All rights reserved.
