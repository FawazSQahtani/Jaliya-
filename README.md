# Jaliya · جالية

A community platform for expats in Saudi Arabia, in English and Arabic.

**[Open the live demo](https://fawazsqahtani.github.io/Jaliya-/)**

> **This is a prototype.** All listings, businesses, deals, events and jobs are made-up samples.

## What it includes

| Section | What it does |
|---|---|
| Properties, Vehicles, Classifieds | Browse and filter ads, and post your own |
| Services | Directory of service providers with ratings |
| Jobs, Deals, Events, News | Open roles, member offers, meetups and practical stories |
| New arrivals | 13-step paperwork checklist for the first 90 days, with official platforms |
| Q&A | Ask, answer and upvote questions |
| Guides | Steps for the Iqama, driving licence, Ejar, family visas and national address |

Also: search across all sections in both languages, a city filter (Riyadh, Jeddah, Khobar), right-to-left Arabic, the Hijri date, the next prayer time, dark mode and a mobile layout.

## Where is the CSS and JavaScript?

Everything is inside **`index.html`**. There is no build step and nothing to install.

```
index.html
├── <head>        page title, fonts and base styles
├── <style>       CSS: header, home page, sections, footer, final look
├── <header>      logo, menu, city filter, language button
├── <main>        one <section> per page (v-home, v-properties, v-jobs ...)
├── <footer>      links and newsletter box
├── <dialog>      pop-up forms: ask a question, post an ad
└── <script>      JavaScript and content
```

To change something, search `index.html` for:

| To change | Search for |
|---|---|
| Colours | `--deep`, `--cta`, `--brand` |
| Arabic text for fixed labels | `const AR=` |
| Text built by the script, both languages | `const D=` |
| Property, car and classified ads | `const SEED_ADS=` |
| Service providers | `const services=` |
| Jobs, events, deals, stories | `const jobs=`, `const events=`, `const deals=`, `const news=` |
| Questions and answers | `const SEED_THREADS=` |
| Arrival checklist and government links | `const ARR=`, `const GOV=` |
| How pages are drawn | `function render()` |
| Search | `function search(` |

## Run it on your computer

Download `index.html` and open it in a browser. The fonts need an internet connection.

## Not built yet

- Accounts and sign-in
- A server and database: ads, questions and answers are saved only in the visitor's own browser
- Newsletter, social media links, terms and contact pages
- Photos on listings

## ملخص

جالية منصة مجتمعية للمقيمين في السعودية بالعربية والإنجليزية. هذا نموذج أولي، وجميع الإعلانات والجهات والوظائف فيه أمثلة غير حقيقية. الموقع كله، بما فيه التصميم والبرمجة، موجود في ملف `index.html`.
