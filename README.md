# Jaliya · جالية

A community platform for expats in Saudi Arabia, in English and Arabic.

**[Open the live demo](https://fawazsqahtani.github.io/Jaliya-/)**

> **This is a prototype.** All listings, businesses, deals, events and jobs are made-up samples.

## What it includes

The homepage asks "What do you need help with?" and leads to:

| Section | What it does |
|---|---|
| Settle in | 13-step checklist for the first 90 days, plus guides and official government sites |
| Homes | Flats, villas and rooms, with filters for rent or buy, bedrooms and price |
| Buy & sell | Cars, furniture, electronics and kids' items |
| Jobs | Roles open to expats |
| Services | Directory of service providers with ratings, and member deals |
| Community | Questions and answers, events and meetups |
| Saved | Listings and messages kept in the visitor's browser |

Every listing, job and service has its own page. Also: search across all sections in both languages, a city filter (Riyadh, Jeddah, Khobar), right-to-left Arabic, dark mode and a mobile layout.

## Where is the CSS and JavaScript?

Everything is inside **`index.html`**. There is no build step and nothing to install.

```
index.html
├── <head>     page title and fonts
├── <style>    all the CSS
├── <body>     empty places for the header, page, footer and pop-ups
└── <script>   JavaScript: text, sample content, pictures and pages
```

To change something, search `index.html` for:

| To change | Search for |
|---|---|
| Colours | `--deep`, `--green`, `--gold` |
| Fixed text, English and Arabic side by side | `const S={` |
| Arabic category names | `const CAT_AR=` |
| Property, car and item ads | `const SEED_ADS=` |
| Extra details for each ad | `const FACTS=` |
| Service providers | `const services=` |
| Jobs, events, deals, stories | `const jobs=`, `const events=`, `const deals=`, `const news=` |
| Questions and answers | `const SEED_THREADS=` |
| Checklist and government links | `const ARR=`, `const GOV=` |
| Drawn pictures | `function scene(` |
| Each page's layout | `const V={` |
| Pop-up forms | `const D={` |

## Run it on your computer

Download `index.html` and open it in a browser. The fonts need an internet connection.

## Not built yet

- Accounts and sign-in
- A server and database: ads, questions, answers and messages stay in the visitor's own browser, and messages are not sent to anyone
- Real photos on listings (the pictures are drawings)
- Terms, privacy and contact pages

## ملخص

جالية منصة مجتمعية للمقيمين في السعودية بالعربية والإنجليزية. هذا نموذج أولي، وجميع الإعلانات والجهات والوظائف فيه أمثلة غير حقيقية. الموقع كله، بما فيه التصميم والبرمجة، موجود في ملف `index.html`.
