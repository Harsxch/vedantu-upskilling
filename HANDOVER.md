# Handover: deploy and rebuild

Everything needed to run this site is in this repo. No database, no private packages, no secret keys. Payments happen on Vedantu's existing checkout pages; this site only links to them.

## Requirements
Node 20.9 or newer, and npm.

## Run in production
```bash
git clone https://github.com/Harsxch/vedantu-upskilling.git
cd vedantu-upskilling
cp .env.example .env.production   # then edit the values
npm ci
npm run build
npm run start                     # port 3100
```
For another port: `npx next start -p 8080`. Put your usual HTTPS reverse proxy or load balancer in front, and keep the process running with your process manager.

On Vercel: import the repo, keep the defaults, add the env vars, deploy, then attach the domain.

A plain static file host will not work: `/c/<creator>` is rendered on the server.

## Environment variables
Set these **before** `npm run build`. They are baked in at build time, so any change needs a rebuild. All are public values, visible in the browser.

| Name | Needed | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | Yes | Final domain with `https://`. Used for canonical URLs, sitemap and social previews. |
| `NEXT_PUBLIC_GA4_ID` | No | Google Analytics 4 ID |
| `NEXT_PUBLIC_META_PIXEL_ID` | No | Meta Pixel ID |
| `NEXT_PUBLIC_NOTIFY_ENDPOINT` | No | Receives interest-form sign-ups as a JSON POST: `{name, contact, course, ref}`. Without it, sign-ups are not stored. If it is on another domain, it must allow CORS. |

## Check after deploying
- `/`, `/courses` and each course page load.
- `/sitemap.xml` shows the final domain.
- Every Enrol button opens the right Vedantu checkout at the right price.
- Open `/c/test-creator`, then click Enrol: the checkout URL should carry `ref=test-creator`.

## Change or rebuild
- Courses, prices, checkout links: `src/content/courses.ts`
- Site-wide facts, such as the enrolment count: `src/content/site.ts`
- Colours and themes: `src/app/globals.css`
- Teacher photos and certificates: `public/images/`
- Before pushing: `npm run lint && npm run typecheck && npm run build`
- Architecture and design notes: `README.md`. Original brief: `CLAUDE.md` (some details are older than the built site).

## Open before public launch
- Real text for About, Contact, Refund, Terms and Privacy (currently placeholders).
- Confirm the strike-through prices are valid MRPs.
- Content for Personality Development and Video Editing.
- Confirm whether AI Study Mastery is live or launching soon.
- Approved Vedantu logo (currently a text placeholder).
- Confirm Vedantu checkout reads `utm_*` and `ref`, or creator sales will not be attributed.
