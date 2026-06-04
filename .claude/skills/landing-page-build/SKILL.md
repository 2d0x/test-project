---
name: landing-page-build
description: Use this skill when the user wants to build a landing page or single-page website. Triggers include "build a landing page", "make a landing for X", "single-page website", "promo page", "marketing page", "lead magnet page". In Russian — "сделай лендинг", "одностраничник", "продающую страницу", "лендос для X". Pick the simplest tech that delivers — static HTML for a fast launch, frameworks only when the project clearly justifies them.
---

# Landing Page Build

## Purpose

Build a landing page that loads fast, converts well, deploys easily.
Choose the simplest stack that does the job — over-engineering kills
landing pages.

## When to use

- "Make a landing page for my course / SaaS / Telegram channel / event"
- One-page promo / lead-magnet / sign-up
- Personal site / portfolio
- Coming-soon / waitlist page

## When not to use

- Multi-page application — that's a website, not a landing
- Authenticated app behind login
- E-commerce with cart logic
- Complex blog or CMS-backed site

## Tech selection — order of preference

1. **Plain HTML + CSS + a tiny JS** — fastest to build, fastest to load,
   easiest to host. Default for most landings.
2. **Astro** — for landings that need MDX content, multiple sections,
   image optimization out of the box.
3. **Next.js (App Router) static export** — only if the user already
   knows React, or if there's a clear plan to grow into a real app.
4. **Webflow / Tilda / Framer / no-code** — out of scope for this skill,
   suggest if the user doesn't want code.

Avoid: heavyweight CMSes, full SPA frameworks for a single page,
client-side rendering for content that's static.

## Process

### 1. Clarify the goal (one question max)

If the user said "make a landing" without context — ask:

> "Один вопрос перед стартом: что должен сделать посетитель этой
> страницы — записаться на курс / оставить email / купить / перейти в
> Telegram?"

After that, don't ask more. Make assumptions, state them.

### 2. Sketch the structure

Standard landing has 5-7 sections in this order:

1. **Hero** — главный заголовок, подзаголовок, CTA-кнопка, опционально
   картинка/видео
2. **Социальное доказательство** — логотипы клиентов / отзывы / цифры
3. **Проблема / боль** — что плохо у целевого пользователя сейчас
4. **Решение** — что предлагается, ключевые выгоды (3-6 пунктов)
5. **Как это работает** — пошагово (3-5 шагов)
6. **Цены / тарифы** — если применимо
7. **FAQ** — реальные возражения, не выдуманные
8. **Финальный CTA** — повторный призыв
9. **Футер** — контакты, юр. инфо

Don't blindly include all of these. Cut sections that don't help the
goal.

### 3. Set up the file structure

For plain HTML:
```
landing/
├── index.html
├── styles.css
├── script.js (optional, only if needed)
├── assets/
│   ├── images/
│   └── favicon.ico
├── README.md
└── .gitignore
```

For Astro:
```bash
npm create astro@latest landing -- --template minimal
```

### 4. Write the HTML semantically

- `<header>` for the top bar
- `<main>` wrapping all sections
- `<section>` per landing block, each with a `<h2>`
- `<footer>` at the bottom
- `<nav>` for navigation
- `<button>` for actions, `<a>` for links — never reverse

Always include:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><Page title></title>
  <meta name="description" content="<page description, ≤160 chars>">

  <!-- Open Graph (для шаринга в соцсетях) -->
  <meta property="og:title" content="<title>">
  <meta property="og:description" content="<description>">
  <meta property="og:image" content="https://<domain>/og-image.png">
  <meta property="og:url" content="https://<domain>/">
  <meta property="og:type" content="website">

  <link rel="icon" href="/favicon.ico">
  <link rel="stylesheet" href="styles.css">
</head>
```

### 5. Style with care

- Mobile-first: `@media (min-width: 768px)` for tablet/desktop
- Use system font stack OR a single web font with `font-display: swap`
- Limit line length: `max-width: 65ch` for body text
- Touch targets ≥44×44px
- Contrast ratio AA minimum (use https://webaim.org/resources/contrastchecker/)
- One primary CTA color, used consistently

### 6. Performance

- Compress images: WebP/AVIF, sized for the slot they fill
- Lazy-load below-the-fold images: `<img loading="lazy">`
- Inline critical CSS for the hero, defer the rest
- No render-blocking JS in `<head>` — `defer` or `async` always
- No 5MB hero videos. If video — H.264 mp4, sized for max 1080p,
  poster image, controls or autoplay-muted-playsinline

Target Lighthouse score 90+ on mobile for performance.

### 7. Forms (if collecting emails / registrations)

Don't roll your own backend for a landing. Use:

- **Tally.so** / **Typeform** — for full forms with logic (free tier
  generous)
- **Formspree** / **Web3Forms** — submit to email
- **Telegram bot** as endpoint — if integrating with Telegram-based
  flow (use `automation-script-build` skill)
- **Google Sheets via Apps Script** — if data should land in a sheet

Always:
- Honor the `name="email"` and use `type="email"` for validation
- Show clear success state ("спасибо, я с вами свяжусь")
- Don't redirect to a generic page — keep the user on the landing

### 8. Analytics

Pick one. Don't add three.

- **Plausible** / **Umami** — privacy-first, lightweight, no cookie banner needed
- **Yandex Metrika** — для российской аудитории
- **GA4** — если уже знаком, иначе не стоит тащить

Add the analytics snippet **before** `</head>`. One snippet, no GTM
unless you actually need tag management.

### 9. Deployment

| Где деплоить | Когда |
|---|---|
| **GitHub Pages** | Самое простое, бесплатно, но медленнее на пуш-деплое |
| **Cloudflare Pages** | Быстрее GitHub Pages, есть аналитика, бесплатно |
| **Vercel** | Если будешь расти в полноценный Next.js |
| **Netlify** | Альтернатива Vercel, схожий UX |
| **Свой VPS** | Если уже есть и хочешь все в одном месте |

Деплой через `git push` — настрой автодеплой на push в main.

Подключи custom-домен через CNAME / A-record. HTTPS — через Let's
Encrypt автоматически.

### 10. Pre-launch checklist

- [ ] Mobile look correct (open in DevTools responsive mode)
- [ ] All links go where they should
- [ ] CTA visible above the fold
- [ ] Form sends and you get the lead/email
- [ ] OG image renders correctly (test:
  https://www.opengraph.xyz/)
- [ ] Favicon shows in browser tab
- [ ] Lighthouse score ≥90 on mobile (Chrome DevTools → Lighthouse)
- [ ] No console errors / 404s in network tab
- [ ] HTTPS работает, не показывает warning
- [ ] `robots.txt` корректный (`User-agent: *\nAllow: /`)
- [ ] `sitemap.xml` если будут несколько страниц

## Output template

```markdown
# Landing: <Project>

## Goal
<one sentence — what the visitor must do>

## Stack
- HTML + CSS + minimal JS (or Astro / Next.js)
- Forms: <service>
- Analytics: <service>
- Deploy: <platform>

## Sections (in order)
1. Hero — ...
2. ...

## Files plan
- index.html — структура
- styles.css — стили
- assets/ — картинки, favicon

## Pre-launch checklist
- [ ] ...
```

## Anti-patterns

- React / Next.js / Vue для статичной страницы из 7 секций
- Hero-видео на 50MB
- 5 разных шрифтов на одной странице
- Marquee / parallax / glassmorphism — только если это правда
  улучшает конверсию
- Cookie banner на странице, где не используются tracking-cookies
- Лендинг без single, jarring main CTA
- "Попап через 2 секунды после загрузки" — раздражает, чаще снижает конверсию
- Stock-фото с улыбающимися людьми у белой доски
- Длинные wall-of-text без визуальной структуры
