# AI Wakeel — Urdu Legal Guidance Assistant

A simple, mobile-friendly legal *guidance* assistant for ordinary people in Pakistan. Pick your issue — rent dispute, cheque bounce, FIR, family matters, land/property — and get step-by-step guidance in easy Urdu: what to do, which documents to prepare (with a tick-off checklist), and where to go (court, police station, union council).

> **Disclaimer — اہم اطلاع:** یہ صرف عمومی رہنمائی ہے، قانونی مشورہ نہیں۔ This app provides general guidance (*rehnumai*) only, **not legal advice**. Every case has different facts, and law and procedure can vary by province and change over time. Always consult a qualified lawyer before taking any step. The disclaimer is shown prominently at the top of the app in both languages.

## Problem

When a common person in Pakistan faces a legal problem — a tenant who won't pay, a bounced cheque, police refusing an FIR — they usually don't know the first step, which papers to take, or even which building to go to. Legal information online is mostly in difficult English, and a first visit to a lawyer or court without preparation wastes time and money.

AI Wakeel solves the "where do I start?" problem with:

- Plain, everyday Urdu (with an English toggle) instead of legal jargon
- The five most common issue categories, each with concrete steps
- A documents checklist so the first visit to court/thana is not wasted
- Clear "where to go" for every issue
- One screen, no sign-up, works offline

## Features

- **5 issue categories**, each with full Urdu + English content:
  - 🏠 **کرایہ داری کا تنازع / Rent dispute** — notice, Rent Controller, eviction basics
  - 🧾 **چیک باؤنس / Cheque bounce** — bank return memo, legal notice, FIR under 489-F PPC, summary suit (Order 37 CPC)
  - 🚔 **FIR درج کروانا / Registering an FIR** — written application, diary number, 22-A/22-B CrPC route if police refuse
  - 👨‍👩‍👧 **خاندانی معاملات / Family matters** — khula, maintenance, child custody, Union Council divorce certificate
  - 🌾 **زمین / جائیداد / Land & property** — fard-e-malkiat, illegal occupation, stay/injunction, demarcation
- **Guided steps** — numbered, in order, written the way you'd explain to a neighbour
- **Documents checklist** — tick off each document as you prepare it, with a progress bar ("3 / 6 دستاویزات تیار")
- **Where to go** — court / police station / union council / revenue office, highlighted in its own box
- **Practical tip** per category (e.g. verify the fard yourself before buying land)
- **General guidance card** — agree lawyer's fee in advance, free legal aid via district bar, keep copies, note deadlines, Police 15
- **Urdu-first RTL interface** with a one-tap **English toggle** that flips the whole layout direction and translates every string
- **Print button** — print the selected guidance to take along to court/thana
- **Prominent disclaimer** in both languages: guidance, not legal advice
- **Mobile-responsive** — designed phone-first, works on desktop too

## How to Run

No build step, no server, no internet needed.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click the file, or open it via `file://`).
3. Pick your issue category and follow the steps; tick documents off as you prepare them.

That's it. The whole app is a single self-contained HTML file with inline CSS and JavaScript and no external fonts, images, libraries or CDN links. Nothing is sent to any server; checklist ticks live only in the open page.

## Tech Stack

- **HTML5** — semantic, accessible markup; `dir="rtl"`/`dir="ltr"` switching for Urdu/English
- **CSS3** — inline styles, CSS variables, responsive grid, logical properties (`padding-inline-start`) so lists flip correctly with direction, print stylesheet
- **Vanilla JavaScript** — no frameworks; bilingual content model (each category carries `ur` and `en` versions of title/steps/documents/where/tip), render-on-select, in-page checklist state
- No dependencies, no build tools

## How It Works

1. **Content model** — guidance is structured data, not hard-coded pages: each category has an icon plus Urdu and English objects with `title`, `desc`, `intro`, `steps[]`, `docs[]`, `where` and `tip`. Adding a category or a language is a data edit, not a code rewrite.
2. **Language toggle** — switching language re-renders all strings and flips `document.dir`, so the layout, lists and alignment mirror correctly.
3. **Checklist** — document ticks are kept per category in page state, with a live progress bar; switching category or language does not lose your ticks.

## Screenshots

<!-- Add screenshots here, e.g.: -->
<!-- ![Issue categories in Urdu](screenshots/categories-urdu.png) -->
<!-- ![Cheque bounce guidance with documents checklist](screenshots/cheque-guidance.png) -->
<!-- ![English mode](screenshots/english-mode.png) -->

_Screenshots to be added._

## Future Scope

- More categories: labour/employment, consumer complaints, cybercrime (FIA), traffic challan, inheritance (wirasat), bail basics
- Province selector, since procedure and forums differ (e.g. rent laws)
- Guided question flow ("کیا آپ کے پاس تحریری کرایہ نامہ ہے؟") that tailors the steps to the user's situation
- Ready-made application/notice templates (FIR application, legal notice draft) to fill and print
- Lawyer/legal-aid directory by city, with free legal aid contacts
- Voice read-aloud of guidance for users who cannot read
- Save/print checklist state across visits

## Disclaimer

This is a demo providing general public guidance only — **not legal advice**, and not a substitute for a qualified lawyer. Laws, court fees and procedures change and vary by province; verify current requirements before acting. If life or property is in immediate danger, call Police 15 first.
