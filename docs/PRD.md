# PRD: Outdoor experiences site template

Dec 16, 2026 · @Mutombo Kabau

## Overview

We will build one website template that can be re-skinned for each of the three Instagram pages: @reelmonsterfish, @southernafricafishing and @wildlife\_of\_africa.

The brand works like an agent for outdoor experiences. People send in their fishing and safari photos and videos, the brand reposts the best ones on Instagram, and businesses can pay or partner to get their products promoted.

Today all three pages run on "tag us to get featured" and have no link in their bio. The site gives them one place to send people: to submit content, get in touch, or ask about advertising.

## Goals and success measures

The site succeeds if it turns Instagram followers into submissions and business enquiries.

| Goal | How we measure it |
| --- | --- |
| Get more content to repost | Number of photo and video uploads per month |
| Win advertising and collab deals | Number of collab requests per month |
| Make it easy to reach the brand | Number of contact messages, and reply time |
| Grow the Instagram pages | Followers gained after adding the site link to each bio |
| Launch new pages quickly | Time to set up a new themed copy of the site (aim: under one day) |

Target numbers are still to be agreed (see Open questions).

## Who it's for

| User | What they want | What they do on the site |
| --- | --- | --- |
| Anglers | Their big catch shown off to thousands of followers | Upload photos or videos with credits, like featured posts |
| Safari-goers and wildlife photographers | Their sightings and photos seen and credited | Upload photos or videos, browse the gallery |
| Brands and local businesses (tackle shops, charters, lodges, tour operators) | Reach an outdoor audience | Send a collab or advertising request |
| General visitors and followers | Great photos and to get in touch | Browse, like, send a message, follow on Instagram |
| Page owner (admin) | Good content and leads in one place | Approve uploads, pick Featured posts, read messages |

## Page layout and features

The whole public site is one page, like a dashboard. A sticky top bar jumps to each section, and on phones the sections stack in this order:

1. **Header and hero.** Page logo and name, one big photo or short video loop, a one-line tagline, and two buttons: "Submit your catch / sighting" and "Follow on Instagram".
2. **About us.** Two or three short paragraphs on who runs the page and what it stands for (for example catch and release on @southernafricafishing). Shows follower count and the hashtag to use.
3. **Featured gallery.** The site’s own gallery of photos and videos in a grid. The admin checks each upload and adds the good ones here. Each item shows the credit (name, plus Instagram handle if they gave one), the place, and a like button.
   - Likes gently move a photo’s position: more likes, higher up the gallery. Ranking is light, not a competition.
   - Filter by type where it makes sense (for example species or animal).
   - Pinned favourites always show first.
   - One like per visitor per item, with no sign-in needed.
4. **Follow us.** A short strip with the Instagram handle, the hashtag to tag, and a link to the Instagram page. There is no live Instagram feed on the site; the gallery above is the site’s own.
5. **Form carousel.** One card that swipes left and right, with dot indicators under it and arrows on laptop. It holds three forms:
   - **Upload.** Signed-in users get their name and Instagram handle filled in from their profile; guests type them in (see Contributor accounts). The Instagram handle is optional for everyone. Then add photos or videos (several at once), location, date, species or animal, a short caption, and a required tickbox: "I took this, and I give permission for it to be reposted with credit."
   - **Contact.** Name, email, subject and message.
   - **Collab and advertising.** Business name, contact person, email or WhatsApp, website or Instagram, what they want to promote, rough budget, and dates.
   - Each form shows a clear success message after sending, and the visitor can swipe to the next form.
6. **Footer.** Links to the other two sister pages, Instagram link, a privacy note, and the admin login link (small and discreet).

All forms check for missing fields before sending and block spam bots.

## Contributor accounts

Regular uploaders sign in, so their posts are tied to one person and they never retype their details. First-timers can also upload as a guest. Sign-in must take one or two taps and cost R0.

- **Sign in without a password.** Version one uses “Sign in with Google” only. Signing in with an emailed link comes later, once there is a paid domain to send email from. No passwords to remember or reset.
- **Profile, filled in once.** Name, Instagram handle for credit (optional), and contact (email, plus WhatsApp if they want). Every upload form fills these in automatically.
- **Fast repeat uploads.** A signed-in visitor goes straight to the upload form: pick files, add a place and caption, tick consent, send. Visitors stay signed in on their phone for about 30 days.
- **My uploads.** A personal list of everything they sent, each marked Pending, Approved, Featured or Not approved, with the likes each approved post has.
- **Still checked by admin.** Every upload goes to Pending first. Nothing shows on the site until the admin approves it.
- **One account for all three pages.** The same login works on all three sites, so an angler who also does safaris signs in once.
- **Delete my account.** A contributor can delete their profile and their uploads at any time.
- **No login to look around.** Browsing, liking, contact messages and collab requests still need no account.

**Guest uploads.** Anyone can upload without signing in by typing their name and email each time, plus their Instagram handle if they want credit for it. Guest uploads go to Pending like all others and are marked “Guest” for the admin. Guests do not get a “My uploads” list. After sending, a guest sees a prompt: “Sign in with Google to save your details for next time.”

The admin sees each contributor’s uploads together and can block someone who breaks the rules.

## Theming per Instagram page

Each page gets its own copy of the same template. Only a small settings file changes: name, logo, colours, fonts, hero image, About text, Instagram handle, hashtags, gallery filters and any extra section.

| Page | Feel | Colours | Gallery filters | Extra section |
| --- | --- | --- | --- | --- |
| @reelmonsterfish | Bold, high energy, "monster" trophy catches | Deep navy, ocean blue, gold accent | Species (tuna, marlin, GT, shark, kob...) | "Submit your monster" call to action |
| @southernafricafishing | Local, proud, conservation-minded | Sand, ocean blue, small SA flag accents | Species (kob, garrick, yellowtail...) and spot type (shore, rock, ski-boat) | "Then and now" strip of vintage black-and-white catches; catch and release message |
| @wildlife\_of\_africa | Editorial, nature magazine | Warm earth golds, savanna browns, olive green, dark mode option | Animal (lion, leopard, wild dog...) | "Animal facts" cards |

Adding a new page later should only mean filling in a new settings file and uploading a logo and hero photo.

## Admin page

A private, password-protected page lets the page owner control everything that appears on the site. Nothing a visitor uploads goes public until the admin approves it.

- **Login.** A password (or email link) for the owner, with an option to add a second helper later.
- **Upload inbox.** New submissions with preview, credit details and the consent tick. Buttons: Approve, Reject, Pin as Featured, Unpin.
- **Download.** Save the original file and copy a ready-made Instagram caption with the credit (for example "Great kob by @handle, tag us to get featured").
- **Mark as reposted.** Tick when a post has gone out on Instagram, so nothing is posted twice.
- **Messages.** Contact and collab requests in one list, with status: New, Replied, Closed.
- **Gallery tools.** See like counts, hide or delete a post, and change the order of pinned items.
- **Alerts.** An email to the owner when a new upload or collab request comes in.

## Non-functional requirements

- **Mobile first.** Designed for phones first (most visitors come from Instagram), then laptops and tablets. Swipe gestures on phone, arrows and clicks on laptop.
- **Fast.** First screen loads in under 3 seconds on a normal mobile connection. Images are resized and lazy-loaded.
- **Upload limits.** Photos up to about 15 MB and videos up to about 100 MB or 60 seconds (to be confirmed). Clear progress bar while uploading.
- **Privacy (POPIA).** Collect only what is needed, show a short privacy note, never show emails or phone numbers publicly, and delete data on request.
- **Consent.** Store who ticked the consent box and when, for every upload.
- **Security.** See the Security section.
- **Accessible.** Readable text sizes, good colour contrast, alt text on images, and forms that work with a keyboard.
- **Low cost.** Everything must run on free plans until the sites make money (see Budget).
- **Easy to run.** The owner manages content from the admin page with no coding.

## Security

The site handles people’s photos and contact details, so these protections are part of version one. All of them are free.

- **Bot check.** Cloudflare Turnstile on sign-in and on every form, so bots cannot spam uploads or messages.
- **File checks.** Only photo and video types are accepted (for example JPG, PNG, HEIC, MP4, MOV), within the size limits. Anything else is rejected.
- **Rate limits.** A cap on how many uploads, messages and likes one person or device can send per hour.
- **Private pending storage.** Uploads waiting for approval sit in private storage that only the admin can open. Only approved files are made public.
- **Database not public.** The database can only be reached by the site’s own code, never directly from the internet.
- **Contact details never public.** Emails and phone numbers are never shown on the site, only the name and Instagram handle chosen for credit (in line with POPIA).
- **Admin locked down.** The admin page sits behind Cloudflare Access, and the Cloudflare account itself uses two-factor sign-in (2FA).
- **Secure connection.** The whole site runs over HTTPS.

Guest uploads are safe with these rules because nothing goes public until the admin approves it. Guests get tighter limits than signed-in users: a bot check on every upload, at most 3 uploads a day per device, and a smaller video size.

## Budget

The budget is R0 until the sites start making money. Version one must run entirely on free plans.

- **Hosting, storage and database.** Free tiers only (Cloudflare Workers, R2 and D1). These are enough for a small site at launch.
- **Admin login.** Free tier of Cloudflare Access (free for small teams). Contributor sign-in uses free Google sign-in. Email-link sign-in waits until there is a domain.
- **Web addresses.** Free Cloudflare addresses (for example reelmonsterfish.yourname.workers.dev) instead of paid domains.
- **Later, once there is income.** Buy custom domains (for example reelmonsterfish.com) and upgrade plans only if traffic or storage goes past the free limits.

Any feature that needs a paid service is left out of version one or swapped for a free option.

## Out of scope for the first version

- Passwords, and sign-in by emailed link (version one is Google sign-in only)
- Online payments or a shop
- Automatic posting to Instagram (the owner reposts by hand)
- Comments on gallery posts
- Multiple languages

## Open questions

- [ ] Domain names for later, once there is income: one per page (for example reelmonsterfish.com) or one main domain with a section per page?
- [ ] Which hashtag should each page ask people to use when they tag on Instagram?
- [ ] Who runs the admin: Dan alone, or a helper too? One login for all three sites or one each?
- [ ] Should the sites share one admin inbox, so the owner sees all three pages in one place?
- [ ] Video: are uploads of video needed in version one, and what size limit is fair?
- [ ] Advertising: show prices or packages on the site, or just collect requests?
- [ ] Should a "Sponsors" or "Partners" strip show businesses that paid for promotion?
- [ ] Where should form alerts go: email, WhatsApp, or both?
- [ ] Target numbers for the success measures (uploads and collab requests per month).
- [ ] How much income should come in before we start paying for domains or upgrades?

## Next steps

1. Review this PRD and answer the open questions.
2. Make a clickable design mock-up of the one-page layout for one page first (suggested: @wildlife\_of\_africa, the largest at about 5k followers).
3. Pick the tech setup: hosting, storage for uploads, and how the admin login works.
4. Build the template and the admin page, then test on phones and laptops.
5. Theme and launch the other two pages from the same template.
6. Add the site link to each Instagram bio.
