# Outdoor experiences site: architecture decisions (ADRs)

Dec 16, 2026 · @Mutombo Kabau

We propose one themed template, Next.js on Cloudflare (Workers, R2 and D1), a password-protected admin behind Cloudflare Access, on-site likes in place of the Instagram API, and Google sign-in for contributors. All five decisions are Proposed and wait for your review.

## What an ADR is

An Architecture Decision Record (ADR) is a short note about one important technical choice. It says what problem we faced, what we chose, what else we looked at, and what the choice means for us later. Keeping these notes means anyone who joins later can see why the site is built the way it is, without asking.

Each ADR below has five parts:

- **Status:** Proposed (not agreed yet), Accepted, or Replaced.
- **Context:** the problem and the facts that matter.
- **Decision:** what we will do.
- **Alternatives:** the other options and why we did not pick them.
- **Consequences:** what gets easier, what gets harder, and what it costs.

These ADRs build on the [PRD: Outdoor experiences site template](https://claude.ai/artifact/93V61eNvXpDbYN6gFFH1Rx).

## ADR-001: One template, themed per Instagram page

**Status:** Proposed

**Context.** There are three Instagram pages today: @reelmonsterfish (about 2.9k followers), @southernafricafishing (about 4.3k) and @wildlife\_of\_africa (about 5k). They share the same job: collect photos, credit people, repost, and win advertising deals. They differ in look: colours, fonts, hero photo, gallery filters and one extra section each. The PRD aims to launch a new page in under one day.

**Decision.** Build one codebase. Each page is a small settings file (name, logo, colours, fonts, hero image, About text, handle, hashtags, filters, extra section) plus its images. Each page is built and deployed as its own site with its own web address, from the same code. All three sites share one admin page and one database, and each upload is tagged with the page it came from.

**Alternatives.**

- *Three separate sites, built one by one.* Each could look fully unique, but every fix or new feature has to be made three times, and they drift apart.
- *One site with three sections (for example site.com/fishing).* Cheapest to run, but each page loses its own identity and its own link in bio.
- *A website builder such as Wix or Squarespace.* Quick to start, but the swipe form carousel, likes and approval inbox are hard to build there, and monthly fees add up for three sites.

**Consequences.**

- A fix or feature lands on all three sites at once.
- A fourth page means a new settings file and a logo, not new code.
- The template must stay flexible: a feature only one page wants (like "Then and now") has to be an optional section switched on in settings.
- The budget is R0 for now, so version one uses free Cloudflare addresses (for example reelmonsterfish.yourname.workers.dev) instead of paid domains. Custom domains come later, once the sites make money: about R200 to R300 a year for a .co.za, more for a .com, or one shared domain with subdomains (for example fishing.yourbrand.com) as the cheaper option.

## ADR-002: Where uploads are stored and how the admin logs in

**Status:** Proposed

**Context.** Visitors upload photos (up to about 15 MB) and videos (up to about 100 MB). Nothing goes public until the admin approves it. We must keep a record of who ticked the consent box and when, keep emails and phone numbers private (POPIA), and stay close to free. Only one or two people (Dan and maybe a helper) need to log in to the admin page.

**Decision.**

- **Files** go into [Cloudflare R2](https://developers.cloudflare.com/r2/pricing) object storage. The free tier covers 10 GB of storage a month, and downloads (egress) are free. New uploads land in a private "pending" area; approving one makes it visible on the gallery.
- **Upload path:** the browser sends the file straight to R2 using a short-lived upload link the site creates. This keeps large videos off the web server and shows a real progress bar.
- **Details** (credit name, handle, location, consent tick with time, page, status, likes) go into [Cloudflare D1](https://developers.cloudflare.com/workers/about/pricing), a small database. Its free plan allows 5 GB, 5 million reads and 100,000 writes a day.
- **Admin login** uses [Cloudflare Access](https://www.cloudflare.com/plans/sase-zero-trust.md) in front of the /admin pages. Dan types an email address and gets a [one-time PIN](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/) that expires after 10 minutes. No password to store or forget. The free plan allows up to 50 users, so adding a helper is one line in settings.

**Alternatives.**

- *Store files on Google Drive or Dropbox.* Familiar, but awkward to connect to a website, and public links are slow and can break.
- *Firebase or Supabase (storage, database and login in one).* Good tools, but free storage is smaller (about 1 to 5 GB), and downloads cost money once the gallery gets busy.
- *Our own username and password system.* Full control, but we would have to store passwords safely, build reset emails, and defend against guessing attacks. Too much risk for a two-person admin.
- *Cloudinary for images.* Great resizing, but its free credits run out fast with video.

**Consequences.**

- Storage, database and login all sit with one provider, so there is one account and one bill.
- 10 GB is about 1,000 large photos, or fewer if videos are allowed. Past that, R2 costs about $0.015 per GB a month (about R0.30), so 50 GB is roughly R15 a month.
- Images should be resized on upload (for example a 1,600 px gallery copy) to save space and load fast on phones.
- We are tied to Cloudflare. Files in R2 and data in D1 can be exported, so moving later is work but not a rewrite.
- Open question from the PRD stays open: one shared admin inbox for all three pages is the default here, filtered by page.

## ADR-003: Our own gallery with on-site likes, no Instagram feed

**Status:** Proposed

**Context.** The Featured gallery sorts by "Most liked", and the PRD asks for one like per visitor per item with no sign-in. The photos in the gallery are visitor uploads, so most of them are not on Instagram yet and have no Instagram likes to show. Meta [shut down the Instagram Basic Display API on 4 December 2024](https://developers.facebook.com/blog/post/2024/09/04/update-on-instagram-basic-display-api). The replacement APIs only work for Business or Creator accounts, need a Meta developer app and access tokens that must be renewed, and only cover the page's own posts.

**Decision.** Count likes on our own site. Each gallery item has a heart button. A like is saved in the D1 database (ADR-002) with the item, the page and a one-way scrambled (hashed) visitor ID. The browser also remembers what it liked, so the heart stays filled. Basic limits stop one device from liking hundreds of times a minute. The site shows no Instagram feed or embed. The gallery is the site’s own: the admin checks each upload and adds it to the gallery, visitors can like it, and likes gently move an image up or down. Pinned favourites stay on top. A plain “Follow on Instagram” link stays in the header and footer.

**Alternatives.**

- *Pull Instagram like counts through the official API.* Only works once a photo is reposted, needs Business or Creator accounts and token upkeep, and breaks when Meta changes its rules.
- *Paid feed widgets (for example Elfsight or Smash Balloon).* Easy to embed, but monthly fees for three sites and still no likes for unposted uploads.
- *Likes that need a sign-in.* Harder to cheat, but most visitors won't sign in just to tap a heart. Contributors can sign in (ADR-005), but likes should stay open to everyone.
- *No likes at all.* Simplest, but the admin loses a cheap signal for what to repost next.

**Consequences.**

- Likes work from day one, for every upload, with no dependence on Meta.
- Like counts are soft: someone can clear their browser or switch phones and like again. That is fine for sorting a gallery, but the numbers should not be sold to advertisers as hard figures.
- Ranking is not a headline feature: likes only nudge the order, and the admin always has the final say through approving and pinning.
- No Meta developer app, tokens or feed widget to maintain. If a live Instagram feed is wanted later, it can be added without changing the gallery or likes.

## ADR-004: Hosting and framework

**Status:** Proposed

**Context.** Most visitors arrive from an Instagram bio link on a phone, often on mobile data. The PRD wants the first screen in under 3 seconds, hosting close to free, three themed sites from one codebase (ADR-001), and the storage, database and login chosen in ADR-002. The site is mostly pictures and text, with a few small server jobs: accept a form, create an upload link, save a like, and run the admin page. The developer normally works in React and Next.js.

**Decision.** Build the site with Next.js (React), because that is what the developer already knows. Run it on Cloudflare Workers through [vinext](https://blog.cloudflare.com/vinext-nextjs-on-vite/), Cloudflare’s open-source way to run Next.js apps on Vite. It is the adapter `create-cloudflare` picks by default, and the project was scaffolded with it. Vinext 1.0 (September 2026) supports the App Router, Server Components, Server Actions, route handlers, middleware and prerendering, and it runs on the Workers free plan. If a Next.js feature we need doesn’t work in vinext, fall back to the [OpenNext Cloudflare adapter](https://opennext.js.org/cloudflare). Vercel is not used because its free plan is for non-commercial sites only.

- **Pre-render what we can.** The gallery, About section and themed pages are built ahead of time and refreshed when the admin approves or pins something, so phones get ready-made pages. Server code runs only for forms, upload links, likes, login and the admin page.
- **Keep phone-side JavaScript small.** Use React Server Components by default. Only the swipe form carousel, the like button and the admin inbox run code in the browser.
- **Images are resized on upload** (ADR-002) instead of on the fly, which would add cost on Cloudflare.
- **Theming:** each page's settings file is picked at build time, so one command builds the reelmonsterfish, southernafricafishing or wildlife\_of\_africa site.
- **Cost:** on the [free plan](https://developers.cloudflare.com/workers/about/pricing), static files are free with no limit, and server code gets 100,000 requests a day at up to 10 ms of CPU time each. The Workers Paid plan (about $5 a month) is there if that is outgrown.
- **Code** lives in one private GitHub repository, and each push deploys all three sites automatically.

**Alternatives.**

- *Next.js through the OpenNext adapter.* Runs the real Next.js build and supports Next.js 15 and 16. Kept as the fallback if vinext falls short.
- *Astro on Cloudflare Workers.* Lighter pages for phones, but it is a new framework to learn. Building quickly in a familiar tool matters more here.
- *Next.js on Vercel.* The smoothest place to run Next.js, but the free Hobby plan is non-commercial, and this site sells advertising, so it would need a paid plan.
- *Netlify.* Similar hosting, but storage and a database would sit elsewhere, so more accounts to manage.
- *WordPress on shared hosting.* Familiar admin screens, but slower on phones, needs plugins and security updates, and costs a monthly fee per site.
- *Wix or Squarespace.* See ADR-001: the custom features are hard to build, and three paid plans add up.

**Consequences.**

- Running cost at launch is about R0 a month for hosting, storage and the database. Using free workers.dev addresses, the total at launch is R0.
- Next.js sends more JavaScript to phones than lighter tools do, so client components must stay few to keep the first screen under 3 seconds.
- The developer builds in React and Next.js, which they already know, so work goes faster and is easier to maintain. Any React developer can pick it up later. The free plan allows up to 10 ms of CPU per request, so heavy server rendering could hit that limit; pre-rendering avoids most of it, and Workers Paid raises the limit if needed. Vinext re-implements Next.js rather than running it, so a rarely used feature may behave differently. Its support for the “use cache” directive (Cache Components) is limited, so avoid it. Check vinext’s notes before a major Next.js upgrade.
- Everything sits on Cloudflare, which is simple but is one provider to depend on (see ADR-002).
- Video playback is plain file streaming from R2. If videos become a big part of the site, a video service (for example Cloudflare Stream, paid) may be worth adding later.

## ADR-005: Contributor accounts for people who upload

**Status:** Proposed

**Context.** Contributors should be able to log in. Then we know which uploads come from the same person, they don’t retype their name and Instagram handle every time, and coming back to add more is quick. Uploading must stay very easy, especially on a phone. The budget is R0, and version one runs on free workers.dev addresses with no domain of our own. The admin keeps its own login (Cloudflare Access, ADR-002), and every upload still waits in pending until the admin approves it.

**Decision.** Add contributor accounts using [Better Auth](https://better-auth.com/docs/plugins/magic-link), a free open-source login library that runs inside our Cloudflare Worker and keeps users in the D1 database we already have.

- **Version one: “Continue with Google” sign-in.** One tap on a phone, no password, and it needs no email service or domain of our own. Google sign-in with only name and email is free.
- **Profile saved once:** display name, Instagram handle and home area. The upload form fills these in, so a returning contributor only picks files, adds a caption and taps the consent box.
- **Every upload is linked to the contributor**, so the admin sees all of someone’s uploads together and can spot repeat or trusted contributors.
- **“My uploads” page** shows each upload’s status: Pending, Approved, Featured or Reposted. This gives people a reason to come back.
- **Guest uploads are allowed too**, for people without a Google account or who don’t want to sign in. Guests type their name, handle and email each time and pass a free [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/) bot check. They get tighter limits (for example 5 files per upload and 3 uploads a day per device). Their uploads go to pending like everyone else’s, marked “Guest” in the admin inbox.
- **Later, once there is a domain:** add email login (a magic link or 6-digit code) through [Resend](https://resend.com/docs/knowledge-base/what-is-resend-pricing), whose free plan sends 3,000 emails a month (100 a day).
- **Contact and collab forms stay open to everyone**, so businesses don’t need an account to get in touch.

**Alternatives.**

| Option | Cost | Works with no domain | Why not chosen |
| --- | --- | --- | --- |
| Better Auth in our Worker, users in D1 (chosen) | R0 | Yes, for Google sign-in | Chosen: free, no extra account, data stays with us |
| [Clerk](https://clerk.com/pricing.md) | R0 up to 50,000 users a month | No: [production needs a domain you own](https://clerk.com/docs/guides/development/deployment/production.md) | Polished sign-in screens, but blocked until we buy a domain, and adds a second provider |
| [Supabase Auth](https://supabase.com/pricing.md) | R0 up to 50,000 users a month | Yes | Free projects pause after 7 days without activity, and it adds a second database next to D1 |
| Email magic link only, built by us | R0 | No: [Resend only emails your own address](https://resend.com/docs/knowledge-base/403-error-resend-dev-domain) until a domain is verified, and [Cloudflare Email Service](https://developers.cloudflare.com/email-service/platform/pricing/) needs the paid plan to email the public | Can’t reach contributors at R0 today |
| No accounts, remember details in the browser | R0 | Yes | Easiest, but can’t tell people apart across phones, and no “My uploads” page |

**Consequences.**

- Returning contributors upload in a few taps, and their credit is always spelled the same way.
- Nobody is blocked: people without Google upload as guests. Guest uploads can’t be grouped by person reliably, so the admin should check guest credits before reposting. Security stays sound because nothing goes public without admin approval, and on top of that every upload gets a bot check, rate limits, and file type and size checks, while emails are never shown publicly.
- We store more personal data (name, email, handle), so the privacy note must say so, and people must be able to delete their account and uploads (POPIA).
- A Google sign-in setup is needed once in Google Cloud Console, pointing at each site’s workers.dev address.
- Likes (ADR-003) can stay open to everyone. Signed-in likes could later count as “verified” if that matters to advertisers.
- This changes the PRD, which lists visitor accounts as out of scope for version one.

## Summary

| ADR | Decision | Status | Monthly cost at launch |
| --- | --- | --- | --- |
| 001 | One codebase, a settings file per Instagram page | Proposed | R0 (free workers.dev addresses) |
| 002 | Files in Cloudflare R2, details in D1, admin login by emailed PIN (Cloudflare Access) | Proposed | R0 up to 10 GB of files |
| 003 | Own gallery, admin approves, likes nudge the order; no Instagram feed | Proposed | R0 |
| 004 | Next.js (React), hosted on Cloudflare Workers via vinext (OpenNext as fallback) | Proposed | R0 (paid plan about $5 if outgrown) |
| 005 | Contributor accounts: Google sign-in via Better Auth, users in D1, plus guest uploads; email login once there is a domain | Proposed | R0 |

## Next steps

- [ ] Review each ADR and mark it Accepted, or leave a comment with changes
- [ ] Later, once there is income: decide domains (one per page, or one shared domain with subdomains). Until then, use free workers.dev addresses
- [ ] Confirm whether video uploads are in version one, since they use most of the storage
- [ ] Create a free Cloudflare account and a private GitHub repository when building starts

## Sources

Checked 16 December 2026: [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing), [Cloudflare Workers and D1 pricing](https://developers.cloudflare.com/workers/about/pricing), [Cloudflare Zero Trust plans](https://www.cloudflare.com/plans/sase-zero-trust.md), [Cloudflare Access one-time PIN](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/), [Astro on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro), [Meta: update on Instagram Basic Display API](https://developers.facebook.com/blog/post/2024/09/04/update-on-instagram-basic-display-api). Checked 17 December 2026 for ADR-005: Better Auth, Clerk pricing and production docs, Supabase pricing, Resend pricing and domain rules, Cloudflare Email Service pricing (linked in the ADR), and the [vinext 1.0 announcement](https://blog.cloudflare.com/vinext-nextjs-on-vite/) and [OpenNext Cloudflare adapter](https://opennext.js.org/cloudflare) for ADR-004. Rand figures are approximate, at about R18 to the dollar.
