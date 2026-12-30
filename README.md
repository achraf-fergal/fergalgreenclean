# Fergal Green & Clean

A React website for Fergal Green & Clean, built to present the business online and support customer quote requests.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=20232A)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-Animation-88CE02)

## Project overview

This project is a business-facing frontend built with React and Vite. Its dependencies indicate a focus on responsive UI, navigation, interactive content, and motion. The repository also includes a quote-email integration configured through Brevo environment variables.

## Highlights

- **Business website:** a dedicated online presence for a cleaning and green-services brand.
- **Quote request integration:** email delivery configuration through Brevo.
- **Interactive interface:** React Router for navigation and Swiper for carousel experiences.
- **Motion design:** GSAP-powered animation.
- **Modern frontend tooling:** Vite, Tailwind CSS 4, and Oxlint.

## Technology stack

| Area | Technologies |
| --- | --- |
| UI | React 19 |
| Build tooling | Vite 8 |
| Styling | Tailwind CSS 4 |
| Navigation | React Router 7 |
| Motion | GSAP |
| Carousels | Swiper |
| Icons | Lucide React |
| Email integration | Brevo API configuration |

## Run locally

Requirements: a compatible Node.js and npm installation.

```bash
npm install
npm run dev
```

## Available scripts

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

## Environment configuration

The quote email integration expects these environment variables:

```env
BREVO_API_KEY=
BREVO_SENDER_EMAIL=
```

Use local environment files for real credentials. Never commit API keys or production secrets.

## Engineering focus

This project demonstrates the delivery of a business-oriented React frontend, modern CSS tooling, interactive navigation, animation, and integration with an external email service.

---

Built by [Achraf Fergal](https://github.com/achraf-fergal).
