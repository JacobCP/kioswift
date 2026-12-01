# Kioswift site

## What

A public site for Kioswift, Jacob's freelance practice, where someone with a
problem (messy data, repetitive work, an idea for a tool, a question about
whether AI can help) learns that Kioswift starts by understanding how they
actually work, and then designs and builds what fits. They can send a short
note through a form, which reaches Jacob by email and is kept in the admin
panel. The site also carries a simple writing section that Jacob publishes
to from the admin panel.

## Areas

- **Home** — what Kioswift does, how it works, the kinds of work, the form.
- **Contact** — the form, its thank-you, the emails it sends, a plain address.
- **Writing** — articles, listed and readable, published from the admin panel.
- **Admin** — Jacob reads inquiries and writes articles. No visitor accounts.

## Brief

**Who arrives:** anyone who owns a problem, at any size: a small-business
owner, someone running a nonprofit, a manager inside a bigger organization.
Mostly not technical. Often unsure whether their problem is "a software
thing" at all, and wary of being sold to.

**What they should come away with:** these people will take the time to
understand how I work and what I actually need, they will tell me honestly
what makes sense, and they can design and build it, or bring in people who
can. Talking to them costs nothing and commits me to nothing.

**How it sounds:** plain, calm, honest. Speaks as "we", while being open that
Kioswift is a small practice: you talk to the person who designs your
project, and trusted builders come in when a project needs more hands.
Describes problems in the visitor's words before it names any technology.

**Words to avoid:** "transform", "revolutionize", "AI-powered" as a selling
point, "solutions", "leverage", "cutting-edge", "10x", any outcome number.

**What makes them trust it:** the understanding-first process told plainly;
the kinds of work described as problems they recognize; how cost works
explained without hedging (free first call, clear quote before anything
starts, an early prototype so they see it before committing); a real person
replying within a stated time.

## Decided

- Lead message: understanding first, then design and build the thing that fits; mention that the build can be handed to other people. — Jacob
- Brand only: no personal name or photo anywhere on the site. — Jacob (interview)
- No outcome numbers or metrics. — Jacob (interview)
- Kiosks and content filters do not appear on the site. — Jacob (interview)
- Audience is not narrowed by size or sector. — Jacob (interview)
- Voice is "we", with one plain line that Kioswift is a small practice: you talk to the person who designs your project, trusted builders come in when needed. — Jacob
- No client stories or specifics; only general kinds of work. — Jacob
- Kinds of work, as four problem-level headings (wording to be refined at the design step): getting real answers out of your data; taking repetitive work off people's plates; putting AI to work where it actually helps; building the tool that fits how you work. — Jacob
- Cost: no numbers; explain the free first call, a clear quote before anything starts, and an early prototype. — Jacob
- English only. — Jacob
- First step is a short call, reached through a form, not a booking link. — Jacob
- Form asks name, email, and one open box: "What's going on, and what would you like to be different?" — Jacob
- After sending: a thank-you on the page and a short confirmation email to the visitor. — Jacob
- Promised reply time: within 2 business days. — Claude's recommendation; Jacob did not answer, so it stood
- A plain email address (e.g. hello@kioswift.com) shown small under the form. — Jacob; the actual address is Jacob's to supply
- A writing section exists from the start. — Jacob
- One page or several, and the final copy, are settled at the design step, with input from the comparables. — Jacob
- Articles are written in the Filament admin panel as Markdown, with a title, slug, summary and publish date; an article without a publish date, or with one in the future, is a draft and is not public. — Claude
- The Writing link in the navigation is hidden until at least one article is published, so the site never shows an empty section. — Claude
- No comments, tags or categories on articles. — Claude
- Inquiries are read-only in Filament (the form writes them; the panel reads them). — Claude
- The inquiry email to Jacob and the confirmation to the visitor are queued Notifications, copying MessageFailed; the recipient address comes from config, with a key in `.env.example`. — Claude
- Spam: a hidden honeypot field and a per-IP rate limit on the form; a caught submission gets the same thank-you and is not stored. — Claude
- Visitors never sign in. Public registration is removed; `/login` stays for Jacob and leads to `/admin`. — Claude
- The `Message` example, the dashboard, the user-facing app shell and its settings pages are removed. — Claude
- Validation messages say what to do next ("Add your email so we can reply"). — Claude (AGENTS.md)

## Not doing

- Booking links or calendar embeds.
- Client names, case studies, testimonials, logos or any numbers.
- Kiosk or content-filter services.
- Prices or price ranges.
- Hebrew or any second language.
- Visitor accounts, a client portal, newsletters or mailing lists.
- Comments, tags or categories on articles.
- Jacob's name or photo.

## Build order

1. Strip the starter: remove `Message`, the dashboard, the app shell and settings, public registration. Needs nothing.
2. Contact: `Inquiry` model, the form component, both notifications, the read-only Filament resource. Needs 1.
3. Writing: `Article` model, Filament resource, `/writing` and `/writing/{slug}`. Needs 1.
4. Home: layout and copy from the chosen design direction, with the form from 2 and the conditional Writing link from 3. Needs 2, 3 and the design step.

## Done when

Tests in `tests/Feature`:

- `HomePageTest` — a guest gets `/` with the lead message, the four kinds of work, the "small practice" line, how cost works and the form; no personal name appears; the Writing link is absent with no published article and present with one.
- `InquiryTest` — a valid submission stores the inquiry, queues the notification to the configured address and the confirmation to the visitor, and shows the thank-you with the 2-business-day promise; each missing or invalid field shows a message saying what to do; a filled honeypot stores nothing and sends nothing but still shows the thank-you; the rate limit refuses the next submission with a message saying when to try again.
- `ArticlesTest` — a published article appears on `/writing` (newest first) and renders its Markdown at `/writing/{slug}`; a draft and a future-dated article return 404 and are not listed.
- `AdminPanelTest` — an admin can list and read inquiries but has no create or edit action for them; an admin can create, edit and publish articles; a non-admin is refused.
- `RegistrationTest` — `/register` returns 404; `/login` for an admin leads to `/admin`.

Screenshots, clean exits at 375 and 1440:

- `composer shot -- --guest / /writing /writing/<seeded-slug>`
- `composer shot -- /admin/inquiries /admin/articles`
