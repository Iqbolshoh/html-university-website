# 🎓 University Website — `html-university-website`

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A modern, responsive landing page for an IT university / coding school. It shows courses, live statistics, student testimonials and the school's advantages, with a dark and a light theme. Pure HTML, CSS and vanilla JavaScript: no frameworks, no build step.

## 📑 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🌗 **Dark & light theme** — follows the system preference on the first visit, then remembers your choice in `localStorage`.
- 🚀 **Hero section** — headline, call-to-action buttons, quick stats and floating info cards over the hero image.
- 📊 **Animated counters** — students, success rate, mentors and projects count up (ease-out) when the section scrolls into view.
- 📚 **Course cards** — HTML & CSS, JavaScript, React.js and Full Stack with level tags, hours, group size and price in UZS.
- ⭐ **Testimonials** — student reviews with ratings and the role each graduate landed.
- 💎 **Advantages grid** — mentors, modern programs, practical projects, support, certificate and job placement.
- 📱 **Responsive layout** — desktop, tablet and phone; a hamburger menu that closes on link click, outside click or `Esc`.
- 🧭 **Smart navigation** — sticky header with a scroll shadow, active-section highlighting and smooth scrolling that respects the header height.
- ⬆️ **Back-to-top button** and a short **preloader** on first load.
- 🎞 **Reveal animations** — cards fade and slide in one after another with `IntersectionObserver`.

## 📸 Screenshots

### 🖥 Desktop — dark theme

| Hero | Statistics |
|---|---|
| ![Hero, dark](screenshots/01-hero-dark.png) | ![Statistics, dark](screenshots/02-statistics-dark.png) |
| **Courses** | **Testimonials** |
| ![Courses, dark](screenshots/03-courses-dark.png) | ![Testimonials, dark](screenshots/04-testimonials-dark.png) |
| **Advantages** | **Call to action** |
| ![Advantages, dark](screenshots/05-features-dark.png) | ![CTA, dark](screenshots/06-cta-dark.png) |
| **Footer** | **Tablet** |
| ![Footer, dark](screenshots/07-footer-dark.png) | ![Tablet, dark](screenshots/17-tablet-hero-dark.png) |

### ☀️ Desktop — light theme

| Hero | Courses | Advantages |
|---|---|---|
| ![Hero, light](screenshots/09-hero-light.png) | ![Courses, light](screenshots/10-courses-light.png) | ![Advantages, light](screenshots/11-features-light.png) |

### 📱 Mobile (390 px)

| Hero (dark) | Menu open | Courses | Hero (light) | Testimonials (light) |
|---|---|---|---|---|
| ![Mobile hero, dark](screenshots/12-mobile-hero-dark.png) | ![Mobile menu](screenshots/13-mobile-menu-dark.png) | ![Mobile courses](screenshots/14-mobile-courses-dark.png) | ![Mobile hero, light](screenshots/15-mobile-hero-light.png) | ![Mobile testimonials, light](screenshots/16-mobile-testimonials-light.png) |

<details>
<summary>🧾 Full page (dark)</summary>

![Full page, dark](screenshots/08-full-page-dark.png)

</details>

## 🧭 How to Use

1. Open the page: the preloader fades out and the hero appears.
2. Use the top menu (or the ☰ button on phones) to jump to **Courses**, **Students**, **Advantages** or **Contact**.
3. Click the 🌙 / ☀️ button to switch the theme; the choice is kept for your next visit.
4. Scroll down to watch the counters and cards animate in; use the ⬆️ button to get back to the top.

## 🚀 Getting Started

No dependencies and no build step. Clone the repo and open `index.html`, or serve it locally:

```bash
git clone https://github.com/Iqbolshoh/html-university-website.git
cd html-university-website

# any static server works, for example:
python3 -m http.server 8000
# then open http://localhost:8000
```

> 🌐 Fonts (Inter), icons (Font Awesome 6) and the hero image are loaded from CDNs, so an internet connection is needed for the full look.

## 🗂 Structure

```text
html-university-website/
├── index.html          # the whole landing page (hero, stats, courses, testimonials, advantages, CTA, footer)
├── assets/
│   ├── style.css       # theme variables (dark/light), layout, components, responsive rules
│   └── script.js       # theme toggle, menu, scroll effects, counters, reveal animations
├── screenshots/        # images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5** — semantic sections and accessible buttons (`aria-label`).
- 🎨 **CSS3** — custom properties for theming, Grid & Flexbox, keyframe animations, media queries.
- ⚡ **Vanilla JavaScript (ES6+)** — `IntersectionObserver`, `requestAnimationFrame`, `localStorage`, `matchMedia`.
- 🔤 **Google Fonts (Inter)** and 🧩 **Font Awesome 6** icons.

## 🤝 Contributing

Contributions are welcome! Some ideas:

- 📝 A real enrolment / contact form with validation.
- 🌍 Multi-language support (Uzbek / Russian / English).
- 🧑‍🏫 A mentors section and a course details page.
- ♿ More accessibility work (reduced-motion support, focus styles).

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Commit your changes: `git commit -m "feat: add my idea"`
4. Push the branch and open a Pull Request

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 📬 Connect with Me

<p align="left">
  <a href="https://iqbolshoh.uz" target="_blank"><img src="https://img.shields.io/badge/Website-iqbolshoh.uz-4CAF50?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website"></a>
  <a href="mailto:iilhomjonov777@gmail.com"><img src="https://img.shields.io/badge/Email-iilhomjonov777@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/iqbolshoh" target="_blank"><img src="https://img.shields.io/badge/GitHub-iqbolshoh-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://linkedin.com/in/iqbolshoh" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-iqbolshoh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/+998997799333" target="_blank"><img src="https://img.shields.io/badge/Telegram-+998997799333-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://wa.me/998997799333" target="_blank"><img src="https://img.shields.io/badge/WhatsApp-+998997799333-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <a href="https://instagram.com/iqbolshoh.dev" target="_blank"><img src="https://img.shields.io/badge/Instagram-iqbolshoh.dev-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/iqbolshoh_dev" target="_blank"><img src="https://img.shields.io/badge/X-iqbolshoh__dev-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.youtube.com/@iqbolshoh_dev" target="_blank"><img src="https://img.shields.io/badge/YouTube-iqbolshoh__dev-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>
