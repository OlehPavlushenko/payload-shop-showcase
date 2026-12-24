# An online store for Ukrainian businesses on Payload CMS and Next.js

[Українською](README.md) · English

An online store with its own checkout, an admin built around a manager's day, and a page builder. It is made for the way
people buy in Ukraine: Nova Poshta branches picked from a list, cash on delivery, WayForPay cards, Checkbox fiscal
receipts and Telegram alerts. It is one app on an ordinary VPS, with no monthly platform fee.

**Try it:** [demo.bioharmony.com.ua](https://demo.bioharmony.com.ua) (in Ukrainian). One button, no password or sign-up: the
admin with half a year of made-up orders, and the store with every promotion on. You can look at everything; changes are
not saved.

**Go through the checkout to the end:** [bioharmony.com.ua](https://bioharmony.com.ua). For now its orders are test orders and
card payments run in test mode.

Questions are welcome on [LinkedIn](https://www.linkedin.com/in/oleh-pavlushenko-415a5115b/).

> The source code is private. It is available on request for a review.

![The store's home page](images/store.png)

## 99–100 out of 100 in Google PageSpeed

Not an empty page but a working store with photos, filters, a chat and a cart, on a single-core VPS.

| Page | Phone | Desktop | Main content on a phone | On a desktop |
|---|---|---|---|---|
| Home | **99** | **99** | 1.9 s | 0.4 s |
| Catalogue | **100** | **100** | 1.7 s | 0.4 s |
| Product | **99** | **99** | 1.7 s | 0.4 s |

Nothing jumps while a page loads (CLS 0 on all three). Accessibility is 95–100, Best Practices 100.

![Google PageSpeed: the home page on a phone and a desktop](images/pagespeed.png)

Measured on 24 December 2026, [check it yourself](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fbioharmony.com.ua%2F). SEO shows 69 for one reason: until the
launch the store is closed to search engines on purpose.

## Why Payload

I work with Shopify every day, and [the first version of this store](https://github.com/OlehPavlushenko/bioharmony-showcase/blob/main/README.en.md)
was built on it. It worked as a demo but could not become a product: Shopify's terms don't allow taking orders outside
its own checkout. I needed a base where the checkout is mine.

- **Payload** is a CMS and Next.js in one app, open source (MIT). The admin, roles, drafts, versions, media, migrations
  and background jobs are already there, and everything can be extended: fields, screens, buttons, API.
- **Medusa** is the stronger commerce engine, but the blog, pages and banners would need a separate CMS.

For a store with a few hundred products, where one person runs the catalogue, the blog and the orders, I chose one admin.

## For the buyer

- **A one-page checkout.** Nova Poshta (branch, parcel locker, courier) and Ukrposhta; card, cash on delivery or bank
  transfer. The form is saved while it is being filled in.
- **Catalogue and search** with filters, quick view, comparison, wishlist and a short quiz that suggests products.
- **Courses, subscriptions and sets.** A 30, 60 or 90-day supply, regular deliveries the buyer confirms, a set of your own.
- **An account** with Google or password sign-in, orders, bonuses, subscriptions and one-tap reorder.
- **A chat** with an AI assistant that knows the catalogue and the store's rules and calls a person when needed.

![Product page](images/product.png)

![Checkout](images/checkout.png)

<p><img src="images/store-phone.png" width="300" alt="Home page on a phone"> <img src="images/checkout-phone.png" width="300" alt="Checkout on a phone"></p>

## For the manager

The admin opens with what needs doing: whom to call, which card payments failed, what to pack, what is running out.

![Admin home](images/dashboard.png)

- **Orders by stage:** new, confirmed, shipped, received. The Nova Poshta waybill, the PDF label, parcel tracking, the
  Checkbox receipt and refunds are all on the order's page.

![An order](images/order.png)

- **Unfinished checkouts.** Who asked for a call and whose card failed, plus a link that reopens the buyer's cart with the
  form filled in.

![Unfinished checkouts](images/recovery.png)

- **Telegram.** Each chat conversation is one card that updates itself. It makes a sound only when a person is needed, and
  a reply to it reaches the buyer on the site.
- **Analytics:** the funnel, sales channels, products people view but don't buy.

![Analytics](images/analytics.png)

- **Site speed from real visits:** day by day, phones and desktops apart. If an update slows the site down, the chart
  shows it.

![Site speed](images/speed.png)

## For the owner

- **A page builder** with a live preview: over 40 kinds of sections, drafts, undo, A/B tests.
- **18 apps** switched on and off: subscriptions, bonuses, gift cards, sets, the quiz, the prize wheel, feeds for Google,
  Meta, Rozetka and Prom, and more.
- **Roles:** owner, manager, content manager, developer, tester. Each sees their own part.

![Page builder](images/builder.png)

![Apps](images/apps.png)

## How it is built

- **Stack:** Payload 3, Next.js 16, React 19, TypeScript, Tailwind CSS 4. SQLite, with the code prepared for Postgres.
- **The server counts the money.** Prices, discounts, stock and the allowed order state changes are checked there.
- **Large catalogues.** On a copy with 10,000 products the catalogue first opened in 2 s; after I reworked the queries it
  takes 0.27 s (measured on a laptop).
- **Security.** Permissions are checked on the server, not only in the interface. Staff can turn on a second sign-in step
  with a code from an app. The site runs with limited rights on its server: it can't change its own code or keys.
- **Tests:** over 350 automated tests of the rules and calculations, plus over 70 runs of the main scenarios in a browser
  on a phone and a desktop.
- **One-command updates:** a backup, a build beside the running version, migrations, the swap.
- **Backups** of the database and photos leave the server every night, encrypted. Restoring from them has been tested.
- **Built with AI:** made solo with [Claude Code](https://claude.com/claude-code) as a programming partner. The first
  commit was on 1 December 2026.

## About the demo

The buyers, orders and numbers in the admin screenshots are made up. A real brand's products are shown as an example.
Payload's own ecommerce module is still in beta, so the checkout, prices and order rules here are my own.
