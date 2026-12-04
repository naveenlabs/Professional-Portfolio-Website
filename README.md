<div align="center">

<img src="Assets/banner.png" alt="Professional Portfolio Website: CM1040 Web Development" width="100%"/>

<br/>

[![Status: Complete](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Module](https://img.shields.io/badge/CM1040-Web%20Development-515ada?style=for-the-badge)]()
[![Assessment](https://img.shields.io/badge/Assessment-Final-515ada?style=for-the-badge)]()

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)]()
[![Typed.js](https://img.shields.io/badge/Typed.js-2.1.0-8b7cf6?style=flat-square)]()
[![Swiper](https://img.shields.io/badge/Swiper-11-6332F6?style=flat-square&logo=swiper&logoColor=white)]()

**My first website ever: a five-page portfolio for a fictional tech founder, written by hand with no framework and no build step.**<br/>
Dark UI, a lilac-to-indigo gradient and Syne type, with an animated timeline, scroll-triggered skill bars and a testimonial carousel.

[**▶ Live site**](https://naveenlabs.github.io/Professional-Portfolio-Website/Project/) •
[**🎬 Full site tour (MP4)**](Assets/site-tour.mp4) •
[**📄 Design report**](https://naveenlabs.github.io/Professional-Portfolio-Website/Report/)

</div>

<br/>

> [!NOTE]
> **Leo Das is a fictional character** made up for this coursework. The career, projects, testimonials and contact details on the site are all invented.

## ✦ First impression

<div align="center">
<img src="Assets/hero-typing.webp" alt="Homepage hero with the Typed.js headline cycling through four titles" width="92%"/>
<br/>
<sub>Typed.js loops through <b>Full-Stack Developer → Tech Innovator → AI Specialist → Problem Solver</b>, typing at 120 ms and deleting at 70 ms per character.</sub>
</div>

## 🗂️ Five pages, one system

<img src="Assets/pages.png" alt="Full-length captures of all five pages" width="100%"/>

| # | Page | What's on it |
|:-:|------|--------------|
| 01 | **Home** · `index.html` | Typed.js hero, social links, two CTAs and a short "Founder & CEO" intro |
| 02 | **About** · `about.html` | A 6-stop career timeline drawn with CSS keyframes, then 6 technical skill bars and 4 radial skill rings |
| 03 | **Services** · `services.html` | 6 service cards: consulting, full-stack, data & AI, mobile, startups, digital transformation |
| 04 | **Projects** · `projects.html` | 6 project cards with hover reveals, plus a 5-slide Swiper testimonial carousel |
| 05 | **Contact** · `contact.html` | Email, phone and socials beside a form whose fields fade in one after another |

All five pages share one header and footer. `template.js` injects them into every page, so the nav is written once, not five times.

## ✨ Interactions

<div align="center">
<img src="Assets/interactions.webp" alt="Timeline and skill bars animating, project cards on hover, testimonial carousel and contact form" width="92%"/>
</div>

- **Timeline and skills:** over 6 s the timeline line draws itself downward while the milestones drop into place one after another. An `IntersectionObserver` (threshold 0.5) waits until the skills section is on screen before it fills the bars and rings.
- **Projects:** each card lifts and fades in on load. Hovering a card shows a gradient overlay and its description. A second observer (threshold 0.7) reveals the testimonials, and Swiper runs them as a looping carousel with arrows and clickable dots.
- **Contact:** the heading slides in from the left and the form fields rise in at 0.2 s intervals.

🎬 **[Watch the full 50-second tour](Assets/site-tour.mp4)**, which clicks through every page in a real browser.

## 📱 Responsive

<img src="Assets/responsive.png" alt="Five mobile screens: home, hamburger menu, timeline, testimonials and contact" width="100%"/>

Media queries at **1200 / 1024 / 900 / 800 / 768 / 600 / 480 px** take the layout down from a two-column desktop to a single mobile column. Below 800 px the nav collapses into a full-screen hamburger menu (Boxicons) that slides in from the left and closes itself as soon as you scroll.

## 🛠️ How it's built

```mermaid
flowchart LR
    subgraph Pages["5 HTML pages"]
        H[index] --- A[about] --- S[services] --- P[projects] --- C[contact]
    end
    T["template.js<br/>header + footer + menu"] --> Pages
    CSS["template.css (shared)<br/>+ one stylesheet per page"] --> Pages
    J["script.js<br/>IntersectionObservers + Swiper"] --> A & P
    TY["Typed.js"] --> H
    CDN["Google Fonts · Remix Icon · Boxicons"] --> Pages
```

| | |
|---|---|
| **Code** | ~3,660 lines: 1,197 HTML · 2,287 CSS · 176 JS |
| **Styling** | Shared design tokens in `:root` (`#121212` background, `#efd5ff → #515ada` gradient), Flexbox and Grid layouts |
| **Libraries** | [Typed.js 2.1.0](https://github.com/mattboldt/typed.js), [Swiper 11](https://swiperjs.com), [Remix Icon](https://remixicon.com), [Boxicons](https://boxicons.com), all loaded from a CDN |
| **Type** | [Syne](https://fonts.google.com/specimen/Syne) from Google Fonts |
| **Accessibility** | `alt` text on all 18 page images, `aria-label`s on icon-only links and the menu toggle, dark high-contrast palette |
| **SEO** | Meta description, Open Graph and Twitter card tags on every page |

<details>
<summary><b>📁 Project structure</b></summary>

```
Professional-Portfolio-Website/
├── Project/                  ← the website
│   ├── index.html
│   ├── about.html
│   ├── services.html
│   ├── projects.html
│   ├── contact.html
│   └── Assets/
│       ├── css/              template.css + one file per page
│       ├── JS/               template.js (header/footer/menu), script.js (observers, Swiper)
│       └── Images/           portrait, project shots, testimonials, logos
├── Report/                   ← design report
│   ├── index.html
│   └── Images/               desktop + mobile wireframes
├── Assets/                   ← README visuals and the site-tour video
└── LICENSE
```

</details>

## 📄 Design report

<img src="Assets/report-preview.png" alt="The HTML design report next to the desktop and mobile wireframes" width="100%"/>

[`Report/index.html`](Report/index.html) is a web page in its own right. It covers the target audience and site structure, three portfolios that inspired the design (Sam Smith, Denise Chandler, Adham Dannaway), the accessibility and usability decisions, what I had to learn along the way (Typed.js, keyframe timelines, Swiper) and a self-evaluation. It ends with desktop and mobile wireframes of every page.

## 🚀 Run it locally

```bash
git clone https://github.com/naveenlabs/Professional-Portfolio-Website.git
cd Professional-Portfolio-Website/Project
python3 -m http.server 8000      # then open http://localhost:8000
```

You can also just double-click `Project/index.html`. There's no build step and nothing to install. You need an internet connection, because the fonts, icons, Typed.js and Swiper come from CDNs.

> [!TIP]
> The contact form is front-end only. It validates the fields that are required, but it isn't connected to a backend.

## 👤 Author

**Dhanarasu Naveen** · BSc Computer Science, University of London (via SIM Singapore)

## 📝 License

Released under the [MIT License](LICENSE).

<div align="center">
<br/>
<sub>Built for <b>CM1040 Web Development</b> (final) · BSc Computer Science, University of London</sub>
</div>
