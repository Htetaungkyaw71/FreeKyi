# FreeKyi traffic protection

FreeKyi is a static Vite site. Browser metadata requests go directly to TMDB;
there are no application API routes to rate limit on Vercel. Blocking traffic in
React, adding an in-memory rate limiter, or caching HTML cannot prevent abusive
requests from consuming Vercel's CDN request allowance.

## Enforcement in Vercel

The existing project for `freekyi.com` and `www.freekyi.com` is
`prj_8SaN1N8TEYvZdA2YTs1luOBzuiqm`, owned by
`team_N7fzv8ro0kcyz4cs9Pt3Mnm2` (`htetaungkyaw71s-projects`). Confirm this
association in the dashboard before changing firewall settings.

Use the project's Firewall → Rules → Bot Management settings:

- Set **AI Crawlers** and **AI Assistants** to **Deny** to enforce the policy in
  `public/robots.txt` at the firewall.
- Set **Bot Protection** to **Challenge** to challenge traffic identified as
  unwanted automation. Ordinary visitors should remain able to browse; test a
  fresh browser session, movie details, search, and playback after publishing.
- Keep automatic DDoS protection enabled. Do not add broad bypass rules or block
  countries, VPN users, generic `bot` user-agent substrings, or shared browser
  fingerprints without traffic evidence.
- Review Firewall traffic for false positives. Change Bot Protection to **Log**
  if it blocks legitimate visitors, then investigate the matching requests.

These managed bot protections are available on all plans. They do not require
enabling paid BotID Deep Analysis, OWASP inspection, or upgrading the plan.
Requests mitigated by the firewall do not consume billed request/bandwidth usage;
requests it allows still count. No rule guarantees that a project will never
reach its allowance. Crawler identities in historical usage screenshots cannot
be determined without matching request logs.

## Repository protections

- `robots.txt` asks known AI crawlers and assistants to stop crawling, while
  allowing Googlebot and Bingbot. Robots directives are voluntary and can be
  ignored; they are not the firewall.
- `vercel.json` adds browser security headers without restricting the external
  video frames, TMDB connections, or scripts the application currently needs.
- Vite's content-hashed `/assets/` files can stay in browser caches for a year.
  Service workers must revalidate so installed apps can receive updates. Browser
  caching can reduce repeat requests from normal users, but not crawler abuse.
- `.vercelignore` keeps local environment files and generated builds out of
  source uploads. Configure production values in Vercel environment settings.
  Values prefixed `VITE_` are included in the client bundle and must never be
  treated as server secrets.

## Release checks

Run `npm run lint` and `npm run build`. Deploy to the existing project, inspect
the staged production URL, then promote the tested deployment. Check the
canonical domain, a deep link, assets, robots.txt, sitemap.xml, and the response
security headers. Confirm the active firewall settings separately: deploying
`vercel.json` does not enable the project's managed bot protections.

Official references:

- https://vercel.com/docs/vercel-firewall/vercel-waf/managed-rulesets
- https://vercel.com/docs/vercel-firewall/vercel-waf/usage-and-pricing
